# Задание 11. Транзакции

## Поставленная задача

В своей базе данных продемонстрировать проблемы параллельного доступа к данным. Скрипты при их параллельном запуске должны демонстрировать проблемы уровней изоляции PostgreSQL, а также решение этих проблем путём повышения уровня изоляции до минимально необходимого. Пример должен быть осмыслен. Кроме того, продемонстрировать использование точек сохранения

## Что демонстрируется

1 Потерянное обновление (lost update): два администратора одновременно записывают двух разных учеников на разные уроки и списывают уроки из абонемента Студента 1. Оба читают 5, оба пишут 4, хотя должно быть 3
2 Неповторяющееся чтение (non-repeatable read): бухгалтер формирует отчёт по сумме оплат абонемента, дважды проверяет в одной транзакции. Кассир в это время принимает ещё один платёж на 500. Отчёт получается противоречивым
3 Фантомное чтение (phantom read): администратор смотрит загрузку репетитора Александры за неделю дважды. Другой администратор ставит ещё один урок. Количество уроков меняется
4 Точка сохранения (savepoint): администратор принял оплату и пытается поставить урок с некорректным временем (end_time раньше start_time). CHECK-ограничение chk_lessons_time падает, откатываем только ошибочный INSERT урока через savepoint, оплата остаётся

## Подготовка БД

Схема `edu`: `teachers`, `subjects`, `teacher_subjects`, `students`, `subscriptions`, `payments`, `lessons`, `registrations`. Базовые данные: 3 преподавателя, 3 предмета, 4 связи преподаватель-предмет, 2 студента, 1 абонемент (`lessons_left = 5`), 1 платёж на 1000.00, 2 урока (Вводный урок 2026-12-20 и Урок 2 2026-12-21) для репетитора Александры по предмету Математика

<img width="738" height="284" alt="image" src="https://github.com/user-attachments/assets/b0db0acb-4016-49f5-aca0-5d08c5a78cbc" />

Между сценариями выполняется сброс данных:

``
DELETE FROM edu.registrations;
DELETE FROM edu.payments WHERE amount <> 1000.00;
DELETE FROM edu.lessons WHERE name = 'Урок 3';
UPDATE edu.subscriptions SET lessons_left = 5
WHERE subscription_id = (SELECT subscription_id FROM edu.subscriptions ORDER BY subscription_id LIMIT 1);
``

## Сценарий 1. Два администратора списывают уроки (lost update)

Бизнес-смысл: два администратора одновременно оформляют запись двух разных учеников на два разных урока. Каждый списывает по одному уроку из абонемента Студента 1. Изначально 5 уроков, должно остаться 3

### Аномалия при READ COMMITTED

| 1. Окно A| BEGIN ISOLATION LEVEL READ COMMITTED; SELECT lessons_left FROM edu.subscriptions ORDER BY subscription_id LIMIT 1;

| 2. Окно B| BEGIN ISOLATION LEVEL READ COMMITTED; SELECT lessons_left FROM edu.subscriptions ORDER BY subscription_id LIMIT 1;

| 3. Окно A| UPDATE edu.subscriptions SET lessons_left = 4 WHERE subscription_id = (SELECT subscription_id FROM edu.subscriptions ORDER BY subscription_id LIMIT 1); INSERT INTO edu.registrations (lesson_id, payment_id, attended, charged_amount) SELECT (SELECT lesson_id FROM edu.lessons WHERE name = 'Вводный урок'), payment_id, false, 0 FROM edu.payments ORDER BY payment_id LIMIT 1; COMMIT;

| 4. Окно B| UPDATE edu.subscriptions SET lessons_left = 4 WHERE subscription_id = (SELECT subscription_id FROM edu.subscriptions ORDER BY subscription_id LIMIT 1); INSERT INTO edu.registrations (lesson_id, payment_id, attended, charged_amount) SELECT (SELECT lesson_id FROM edu.lessons WHERE name = 'Урок 2'), payment_id, false, 0 FROM edu.payments ORDER BY payment_id LIMIT 1; COMMIT;

| 5. Окно A| SELECT lessons_left FROM edu.subscriptions ORDER BY subscription_id LIMIT 1; SELECT count(*) FROM edu.registrations;

Результат: lessons_left = 4 (должно быть 3), registrations = 2. Оба ученика записаны, но списан только один урок

<img width="705" height="167" alt="image" src="https://github.com/user-attachments/assets/75d25209-6052-4312-be86-bae124883d0b" />

<img width="396" height="173" alt="image" src="https://github.com/user-attachments/assets/8b7859f8-e7ca-40d5-88e8-a8eb6119e0a4" />

### Решение

| 1. Окно A| BEGIN ISOLATION LEVEL REPEATABLE READ; SELECT lessons_left FROM edu.subscriptions ORDER BY subscription_id LIMIT 1;

| 2. Окно B| BEGIN ISOLATION LEVEL REPEATABLE READ; SELECT lessons_left FROM edu.subscriptions ORDER BY subscription_id LIMIT 1;

| 3. Окно A| UPDATE edu.subscriptions SET lessons_left = 4 WHERE subscription_id = (SELECT subscription_id FROM edu.subscriptions ORDER BY subscription_id LIMIT 1); INSERT INTO edu.registrations (lesson_id, payment_id, attended, charged_amount) SELECT (SELECT lesson_id FROM edu.lessons WHERE name = 'Вводный урок'), payment_id, false, 0 FROM edu.payments ORDER BY payment_id LIMIT 1; COMMIT;

| 4. Окно B| UPDATE edu.subscriptions SET lessons_left = 4 WHERE subscription_id = (SELECT subscription_id FROM edu.subscriptions ORDER BY subscription_id LIMIT 1); INSERT INTO edu.registrations (lesson_id, payment_id, attended, charged_amount) SELECT (SELECT lesson_id FROM edu.lessons WHERE name = 'Урок 2'), payment_id, false, 0 FROM edu.payments ORDER BY payment_id LIMIT 1; COMMIT;

| 5. Окно B| ROLLBACK;

| 6. Окно B| BEGIN ISOLATION LEVEL REPEATABLE READ; SELECT lessons_left FROM edu.subscriptions ORDER BY subscription_id LIMIT 1; UPDATE edu.subscriptions SET lessons_left = 3 WHERE subscription_id = (SELECT subscription_id FROM edu.subscriptions ORDER BY subscription_id LIMIT 1); INSERT INTO edu.registrations (lesson_id, payment_id, attended, charged_amount) SELECT (SELECT lesson_id FROM edu.lessons WHERE name = 'Урок 2'), payment_id, false, 0 FROM edu.payments ORDER BY payment_id LIMIT 1; COMMIT;

| 7. Окно A| SELECT lessons_left FROM edu.subscriptions ORDER BY subscription_id LIMIT 1; SELECT count(*) FROM edu.registrations;

На шаге 4 окно B получает ошибку could not serialize access due to concurrent update. После ROLLBACK и повтора итог: 3 урока, 2 ученика

<img width="770" height="168" alt="image" src="https://github.com/user-attachments/assets/7a280f07-0f02-4805-95c2-b3fa9c12025f" />

<img width="401" height="172" alt="image" src="https://github.com/user-attachments/assets/0b2124b4-504e-45d5-9a76-1ec26e4506ab" />

## Сценарий 2. Отчёт по оплатам (non-repeatable read)

Бизнес-смысл: бухгалтер формирует отчёт по сумме оплат абонемента и проверяет дважды в одной транзакции. Между проверками кассир принимает ещё один платёж на 500

### Аномалия при READ COMMITTED

| 1. Окно A| BEGIN ISOLATION LEVEL READ COMMITTED; SELECT sum(amount) FROM edu.payments WHERE subscription_id = (SELECT subscription_id FROM edu.subscriptions ORDER BY subscription_id LIMIT 1);

| 2. Окно B| BEGIN; INSERT INTO edu.payments (subscription_id, payment_date, amount, method, status) SELECT subscription_id, now(), 500.00, 'card', 'paid' FROM edu.subscriptions ORDER BY subscription_id LIMIT 1; COMMIT;

| 3. Окно A| SELECT sum(amount) FROM edu.payments WHERE subscription_id = (SELECT subscription_id FROM edu.subscriptions ORDER BY subscription_id LIMIT 1); COMMIT;

Первое чтение 1000.00, второе 1500.00

<img width="528" height="166" alt="image" src="https://github.com/user-attachments/assets/91cef169-60cb-4b72-b913-d9e2afc035cf" />

<img width="1250" height="170" alt="image" src="https://github.com/user-attachments/assets/7f031fc0-a88c-445a-98a4-3d7c13ce3677" />

### Решение

| 1. Окно A| BEGIN ISOLATION LEVEL REPEATABLE READ; SELECT sum(amount) FROM edu.payments WHERE subscription_id = (SELECT subscription_id FROM edu.subscriptions ORDER BY subscription_id LIMIT 1);

| 2. Окно B| BEGIN; INSERT INTO edu.payments (subscription_id, payment_date, amount, method, status) SELECT subscription_id, now(), 500.00, 'card', 'paid' FROM edu.subscriptions ORDER BY subscription_id LIMIT 1; COMMIT;

| 3. Окно A| SELECT sum(amount) FROM edu.payments WHERE subscription_id = (SELECT subscription_id FROM edu.subscriptions ORDER BY subscription_id LIMIT 1); COMMIT;

Оба чтения дают 1000.00

<img width="1254" height="170" alt="image" src="https://github.com/user-attachments/assets/8e11999d-d357-4aa2-a31d-4b50649426d0" />

<img width="1248" height="167" alt="image" src="https://github.com/user-attachments/assets/ddafb2fa-5ea1-419b-8deb-6b8b1d113237" />

## Сценарий 3. Отчёт по загрузке репетитора (phantom read)

Бизнес-смысл: администратор смотрит сколько уроков у репетитора Александры за неделю и проверяет дважды. Между проверками другой администратор ставит ещё один урок

### Аномалия при READ COMMITTED

| 1. Окно A| BEGIN ISOLATION LEVEL READ COMMITTED; SELECT count(`*`) FROM edu.lessons WHERE teacher_id = (SELECT teacher_id FROM edu.teachers WHERE name = 'Александра') AND lesson_date BETWEEN DATE '2026-12-15' AND DATE '2026-12-25';

| 2. Окно B| BEGIN; INSERT INTO edu.lessons (teacher_id, subject_id, name, lesson_date, start_time, end_time) SELECT t.teacher_id, s.subject_id, 'Урок 3', DATE '2026-12-22', TIME '10:00', TIME '11:00' FROM edu.teachers t JOIN edu.teacher_subjects ts ON ts.teacher_id = t.teacher_id JOIN edu.subjects s ON s.subject_id = ts.subject_id WHERE t.name = 'Александра' AND s.name = 'Математика'; COMMIT;

| 3. Окно A| SELECT count(*) FROM edu.lessons WHERE teacher_id = (SELECT teacher_id FROM edu.teachers WHERE name = 'Александра') AND lesson_date BETWEEN DATE '2026-12-15' AND DATE '2026-12-25'; COMMIT;

Первое чтение 2, второе 3

<img width="1307" height="165" alt="image" src="https://github.com/user-attachments/assets/da91ceeb-dabc-4d0f-b86b-ffec6ab4cd04" />

<img width="1230" height="168" alt="image" src="https://github.com/user-attachments/assets/c07977bb-c0fc-4f2b-8b86-30d20e72c105" />

### Решение при REPEATABLE READ

| 1. Окно A | BEGIN ISOLATION LEVEL REPEATABLE READ; SELECT count(`*`) FROM edu.lessons WHERE teacher_id = (SELECT teacher_id FROM edu.teachers WHERE name = 'Александра') AND lesson_date BETWEEN DATE '2026-12-15' AND DATE '2026-12-25';

| 2. Окно B | BEGIN; INSERT INTO edu.lessons (teacher_id, subject_id, name, lesson_date, start_time, end_time) SELECT t.teacher_id, s.subject_id, 'Урок 3', DATE '2026-12-22', TIME '10:00', TIME '11:00' FROM edu.teachers t JOIN edu.teacher_subjects ts ON ts.teacher_id = t.teacher_id JOIN edu.subjects s ON s.subject_id = ts.subject_id WHERE t.name = 'Александра' AND s.name = 'Математика'; COMMIT;

| 3. Окно A | SELECT count(*) FROM edu.lessons WHERE teacher_id = (SELECT teacher_id FROM edu.teachers WHERE name = 'Александра') AND lesson_date BETWEEN DATE '2026-12-15' AND DATE '2026-12-25'; COMMIT;

Оба чтения дают 2

<img width="1303" height="172" alt="image" src="https://github.com/user-attachments/assets/acf75bc2-2372-4f72-abc3-1a2700ea8b46" />

<img width="1269" height="169" alt="image" src="https://github.com/user-attachments/assets/781e25b0-5975-409b-b3d0-b737eebbcd59" />

## Сценарий 4. Оплата и некорректный урок (savepoint)

Бизнес-смысл: администратор принял оплату 200 рублей и пытается поставить урок с ошибкой (end_time раньше start_time). CHECK-ограничение chk_lessons_time падает. Без savepoint пришлось бы откатывать всю транзакцию и оплата бы тоже пропала. С savepoint откатываем только ошибочный INSERT урока, оплата остаётся

| 1. Окно A| BEGIN; INSERT INTO edu.payments (subscription_id, payment_date, amount, method, status) SELECT subscription_id, now(), 200.00, 'cash', 'paid' FROM edu.subscriptions ORDER BY subscription_id LIMIT 1;

| 2. Окно A| SAVEPOINT before_lesson;

| 3. Окно A| INSERT INTO edu.lessons (teacher_id, subject_id, name, lesson_date, start_time, end_time) SELECT t.teacher_id, s.subject_id, 'Некорректный урок', DATE '2026-12-25', TIME '11:00', TIME '10:00' FROM edu.teachers t JOIN edu.teacher_subjects ts ON ts.teacher_id = t.teacher_id JOIN edu.subjects s ON s.subject_id = ts.subject_id WHERE t.name = 'Александра' AND s.name = 'Математика';

| 4. Окно A| ROLLBACK TO SAVEPOINT before_lesson;

| 5. Окно A| COMMIT;

| 6. Окно A| SELECT sum(amount) FROM edu.payments WHERE subscription_id = (SELECT subscription_id FROM edu.subscriptions ORDER BY subscription_id LIMIT 1); SELECT count(*) FROM edu.lessons WHERE name = 'Некорректный урок';

На шаге 3 падает ошибка new row violates check constraint "chk_lessons_time". После ROLLBACK TO SAVEPOINT и COMMIT оплата 200 сохраняется, а некорректный урок не создаётся. Итог: сумма платежей 1200.00, некорректных уроков 0

<img width="1028" height="324" alt="image" src="https://github.com/user-attachments/assets/2376418d-0736-4f70-be69-ac03d6a87ef4" />

<img width="1255" height="266" alt="image" src="https://github.com/user-attachments/assets/d7a58d04-b80c-408c-810f-0b6dc1739502" />

<img width="617" height="174" alt="image" src="https://github.com/user-attachments/assets/b1a95014-d861-4ff4-b410-e70c065ad3f7" />

