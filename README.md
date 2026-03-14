LogLinter

Линтер для проверки лог-записей в Go.

Что проверяет

1. Первая буква должна быть маленькой go

Неправильно
log.Info("Starting server")
Правильно
log.Info("starting server")

2.Только на английском

Неправильно
log.Info("запуск сервера")
Правильно
log.Info("starting server")

3.Без спецсимволов и эмодзи

Неправильно
log.Info("server started!!!")
Правильно
log.Info("server started")

4.Без чувствительных знаков

Неправильно
log.Info("password: 123")
Правильно
log.Info("user authenticated")


____
Как установить
go build -o loglinter.exe main.go \\ Собрать из исходников

Как использовать
.\loglinter.exe .\example_dir \\Проверяет всю папку
.\loglinter.exe main.go
\\ проверяет конкретный файл

Как запустить
go test ./analyzer -v
