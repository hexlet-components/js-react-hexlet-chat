<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-react-hexlet-chat">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# Заготовка чата на React

[![CI](https://github.com/hexlet-components/js-react-hexlet-chat/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/js-react-hexlet-chat/actions/workflows/nodeci.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-react-hexlet-chat), образовательного проекта.

[Скриншоты чата](https://frontend-chat-ru.hexlet.app)

It's an example of a customized react-project with a backend-server. You can copy it to start developing chat project.

## Зачем это нужно

Заготовку копируют для работы над учебным проектом по чату. В клиенте настроены сборка Vite, тема и уведомления Mantine, переводы i18next и подключение к Socket.IO. При запуске страница показывает заголовок Hexlet Chat.

Пакет `@hexlet/chat-server` предоставляет сервер с авторизацией, каналами и сообщениями. Формы входа и регистрации, маршрутизацию, список каналов и обмен сообщениями в клиенте реализует студент по шагам проекта.

Для следующих шагов установлены React Router, `@mantine/form`, Zustand, TanStack Query и `leo-profanity`. Студент подключает их по мере реализации приложения.

## Requirements

- Node.js 26 & npm 11

## Setup

```bash
make install
```

## Development

```bash
make develop
```

Open <http://localhost:5002>. The API server listens on port 5001; Vite proxies API requests and Socket.IO connections to it.
