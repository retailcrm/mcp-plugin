# RetailCRM plugin

Официальный плагин для работы с RetailCRM. Позволяет подключать AI-агента к RetailCRM через MCP и помогает безопасно находить, проверять и выполнять GraphQL-запросы и мутации.

Один репозиторий объединяет:

1. **RetailCRM MCP server** — удалённый MCP-сервер по адресу `https://mcp.rcrm-tech.ru/mcp`, предоставляющий инструменты для работы с API RetailCRM.
2. **Skill `use-retailcrm`** — инструкции для агента, которые помогают найти подходящие операции, получить необходимую часть схемы, построить и проверить GraphQL-документ, а затем безопасно выполнить его. Перед выполнением мутаций skill требует отдельного явного подтверждения пользователя.

MCP-сервер предоставляет инструменты и доступ к данным, а skill объясняет агенту, как корректно ими пользоваться.

## Установка плагина

### OpenAI Codex

Откройте **File → Settings → Integrations → Plugins**, нажмите **Add → Add a marketplace** и заполните форму:

- **Source:** `https://github.com/retailcrm/mcp-plugin.git`;
- **Git ref:** `main`.

Нажмите **Add marketplace**. После добавления:

1. Откройте вкладку **Personal** в разделе **Plugins**.
2. Выберите **Created by you → RetailCRM**.
3. Нажмите **Install Plugin**, затем **Try Now** или создайте новый чат.

Marketplace также можно добавить из командной строки:

```bash
codex plugin marketplace add https://github.com/retailcrm/mcp-plugin.git
```

Затем установите плагин:

```bash
codex plugin add retailcrm@retailcrm
```

Вместо второй команды можно открыть `/plugins`, выбрать marketplace `retailcrm` и установить плагин `retailcrm` интерактивно. После установки создайте новый тред.

### Claude Code

Добавьте marketplace и установите плагин:

```bash
claude plugin marketplace add https://github.com/retailcrm/mcp-plugin.git
claude plugin install retailcrm@retailcrm-plugin
```

После установки запустите новую сессию Claude Code, чтобы плагин стал доступен.

Установка плагина не требует OAuth-входа. Для обращения к RetailCRM MCP необходимо отдельно настроить персональный токен.

## Аутентификация и подключение MCP

### Получение персонального токена

Создайте персональное MCP-подключение в RetailCRM и скопируйте MCP URL и токен. В примерах ниже используйте MCP URL из CRM. [Инструкция RetailCRM](https://docs.retailcrm.ru/users/ai/mcp/connection/#h-1)

Используйте отдельный токен с минимально необходимыми правами. Не добавляйте значение токена в репозиторий, конфигурационные файлы или сообщения агенту.

Если клиент использует переменную окружения, сохраните токен до его запуска.

```bash
export RETAILCRM_TOKEN="ваш-персональный-токен"
```

Для текущей сессии PowerShell:

```powershell
$env:RETAILCRM_TOKEN = "ваш-персональный-токен"
```

### OpenAI Codex

Добавьте сервер в `~/.codex/config.toml`:

```toml
[mcp_servers.retailcrm_mcp]
url = "https://mcp.rcrm-tech.ru/mcp"
bearer_token_env_var = "RETAILCRM_TOKEN"
enabled = true
enabled_tools = [
  "GqlSearchOperations",
  "GqlDescribeOperations",
  "GqlDescribeTypes",
  "GqlExecuteOperation",
]
```

Перезапустите Codex и проверьте подключение командой `/mcp`.

### Claude Code

Создайте или дополните файл `.mcp.json` в корне проекта:

```json
{
  "mcpServers": {
    "retailcrm_mcp": {
      "type": "http",
      "url": "https://mcp.rcrm-tech.ru/mcp",
      "headers": {
        "Authorization": "Bearer ${RETAILCRM_TOKEN}"
      }
    }
  }
}
```

Перезапустите Claude Code и проверьте подключение командой `/mcp`. В репозиторий можно добавлять конфигурацию со ссылкой на переменную окружения, но не само значение токена.

## Standalone-подключение MCP

RetailCRM MCP можно использовать без установки плагина:

1. Получите персональный токен и сохраните его в `RETAILCRM_TOKEN`, как описано выше.
2. Добавьте сервер в OpenAI Codex:

   ```bash
   codex mcp add retailcrm_mcp \
     --url https://mcp.rcrm-tech.ru/mcp \
     --bearer-token-env-var RETAILCRM_TOKEN
   ```

3. Добавьте сервер в Claude Code:

   ```bash
   claude mcp add --transport http retailcrm_mcp https://mcp.rcrm-tech.ru/mcp \
     --header 'Authorization: Bearer ${RETAILCRM_TOKEN}'
   ```

4. Перезапустите клиент и проверьте доступность `retailcrm_mcp` через `/mcp`.

В standalone-режиме инструменты MCP будут доступны, но skill `use-retailcrm` и его правила построения, проверки и безопасного выполнения операций установлены не будут.

## Подключение в других приложениях

### Алиса AI

Режим «Действуй!» доступен в России с опцией «Алиса Плюс».

1. Откройте [Алису AI](https://alice.yandex.ru/) и выберите _Действуй! → Плагины_. Нажмите **Новый плагин**.
2. Укажите название `retailcrm_mcp`, описание «Работа с заказами и клиентами RetailCRM» и **Адрес MCP-сервера** из RetailCRM.
3. В разделе _Дополнительно_ выберите протокол **Streamable HTTP** и способ авторизации **API-токен**. Заполните поля:
   - **Имя HTTP-заголовка** — `Authorization`.
   - **Шаблон HTTP-заголовка** — `Bearer {token}` с фигурными скобками.
   - **Токен аккаунта** — токен MCP-подключения из RetailCRM.
4. Нажмите **Создать**. Если Алиса запросит подтверждение подключения, подтвердите его. Откройте новый чат в режиме «Действуй!» и отправьте [проверочный запрос](#проверочный-запрос).

[Справка Алисы AI](https://alice.yandex.ru/support/ru/assistant/chat/agent-act)

### Grok Bot

Для настройки нужно приложение Grok Bot для компьютера и подписка с доступом к нему. [Доступ и установка Grok Bot](https://docs.grok.com/grok-bot/get-started)

1. В Grok Bot откройте _Connect apps_ и выберите **Add a custom connector**.
2. В поле **Name** введите `retailcrm_mcp`. Выберите тип **Remote HTTPS** и укажите MCP URL из RetailCRM в поле **Server URL**.
3. Добавьте HTTP-заголовок `Authorization` со значением `Bearer <токен>`. Замените `<токен>` токеном из RetailCRM.
4. Нажмите **Add plugin**. В новом чате наберите `@`, выберите коннектор и отправьте [проверочный запрос](#проверочный-запрос).

[Справка Grok Bot](https://docs.grok.com/grok-bot/computer-and-apps#connect-an-app)

### Perplexity Computer

Пользовательские MCP-коннекторы доступны на тарифах Pro, Max и Enterprise. В рабочем пространстве Enterprise добавление коннекторов может разрешить администратор.

1. Откройте вкладку _Plugins_. Через **Add custom** выберите **Add MCP connector**, затем **Remote**.
2. Введите название `retailcrm_mcp` и MCP URL из RetailCRM.
3. В разделе _Advanced_ выберите **Streamable HTTP** и **API Key**. В поле **API Key** вставьте сам токен из RetailCRM. Perplexity добавит префикс `Bearer`.
4. Отметьте подтверждение в форме и нажмите **Add**. Откройте карточку коннектора и включите его.

Чтобы добавить навык, откройте _Plugins → Add custom → Import plugin from GitHub_ и укажите `https://github.com/retailcrm/mcp-plugin`. Убедитесь, что на странице плагина появился `use-retailcrm`. В новой сессии Computer попросите применить навык к [проверочному запросу](#проверочный-запрос).

[Добавление MCP-коннектора](https://www.perplexity.ai/help-center/en/articles/13915507-adding-custom-remote-connectors) · [Импорт плагина](https://www.perplexity.ai/help-center/en/articles/2026100802-create-or-upload-a-custom-plugin)

### QwenWork

Войдите в личное рабочее пространство QwenWork для Windows или macOS. [Скачать QwenWork](https://qwenwork.ai/download)

1. Откройте _Skills & extensions → Connectors → Add → Fill in Config Manually_.
2. Выберите **Streamable HTTP**. В поле **Server Name** введите `retailcrm_mcp`, в поле **Server URL** укажите MCP URL из RetailCRM.
3. Нажмите **Add Header**. В поле **Header** введите `Authorization`, в поле **Value** — `Bearer <токен>`. Вместо `<токен>` подставьте токен MCP-подключения. Нажмите **Add**.
4. В разделе _Mine → Custom_ убедитесь, что коннектор включён. Разверните его и проверьте список инструментов. Создайте задачу, выберите свой компьютер в меню места выполнения рядом с полем ввода и отправьте [проверочный запрос](#проверочный-запрос).

Чтобы добавить навык, скачайте ZIP плагина со страницы [GitHub Releases](https://github.com/retailcrm/mcp-plugin/releases) и распакуйте его. Откройте папку `skills` и упакуйте находящуюся в ней папку `use-retailcrm` целиком в отдельный ZIP. Затем откройте _Skills & extensions → Skills → Add → Upload skill_ и загрузите этот архив.

[Коннекторы QwenWork](https://docs.qwenwork.ai/desktop/connectors#custom-mcp-services) · [Навыки QwenWork](https://docs.qwenwork.ai/desktop/skills)

### ZCode

1. В ZCode откройте _Settings → MCP Servers_ и нажмите **New**.
2. На вкладке _Form_ выберите область **User** и тип **HTTP**. Укажите название `retailcrm_mcp` и MCP URL из RetailCRM.
3. В поле **Headers (optional)** укажите заголовок в формате JSON. Замените `<токен>` токеном MCP-подключения.

   ```json
   {"Authorization": "Bearer <токен>"}
   ```

4. Нажмите **Save** и убедитесь, что сервер подключился. В новой сессии отправьте [проверочный запрос](#проверочный-запрос).

Чтобы добавить навык, скопируйте [папку `use-retailcrm`](https://github.com/retailcrm/mcp-plugin/tree/main/skills/use-retailcrm) целиком в `~/.zcode/skills/`.

[Настройка MCP в ZCode](https://zcode.z.ai/en/docs/mcp-services) · [Навыки ZCode](https://zcode.z.ai/en/docs/skill)

### Kimi Code

1. [Сохраните токен в `RETAILCRM_TOKEN`](#настройка-токена). Создайте или дополните `~/.kimi-code/mcp.json`. Используйте MCP URL из RetailCRM.

   ```json
   {
     "mcpServers": {
       "retailcrm_mcp": {
         "url": "https://mcp.rcrm-tech.ru/mcp",
         "bearerTokenEnvVar": "RETAILCRM_TOKEN"
       }
     }
   }
   ```

2. Чтобы добавить навык, скопируйте [папку `use-retailcrm`](https://github.com/retailcrm/mcp-plugin/tree/main/skills/use-retailcrm) целиком в `~/.kimi-code/skills/`.
3. Запустите `kimi` из того же терминала. В новой сессии проверьте состояние сервера через `/mcp` и отправьте [проверочный запрос](#проверочный-запрос). Чтобы открыть локальный веб-интерфейс, выполните `kimi web` в терминале с заданной переменной `RETAILCRM_TOKEN`.

[Настройка MCP в Kimi Code](https://www.kimi.com/code/docs/en/kimi-code-cli/customization/mcp) · [Kimi Code в браузере](https://www.kimi.com/code/docs/en/kimi-code-cli/guides/web.html)

### Qwen Code

1. [Сохраните токен в `RETAILCRM_TOKEN`](#настройка-токена) и добавьте MCP-сервер из того же терминала. Используйте MCP URL из RetailCRM. Сохраните одинарные кавычки вокруг заголовка, чтобы клиент подставил токен при подключении.

   ```bash
   qwen mcp add --transport http retailcrm_mcp https://mcp.rcrm-tech.ru/mcp --header 'Authorization: Bearer ${RETAILCRM_TOKEN}'
   ```

2. Чтобы добавить навык, скопируйте [папку `use-retailcrm`](https://github.com/retailcrm/mcp-plugin/tree/main/skills/use-retailcrm) целиком в `~/.qwen/skills/`.
3. Выполните `qwen mcp list` и убедитесь, что у `retailcrm_mcp` статус `Connected`. Запустите `qwen` из того же терминала и отправьте [проверочный запрос](#проверочный-запрос).

[Настройка MCP в Qwen Code](https://qwenlm.github.io/qwen-code-docs/en/users/features/mcp/) · [Навыки Qwen Code](https://qwenlm.github.io/qwen-code-docs/en/users/features/skills/)

### Проверочный запрос

Подставьте номер своего тестового заказа и отправьте запрос в приложении:

> Через коннектор retailcrm_mcp найди заказ №12345 и покажи его текущий статус.

Сверьте статус с карточкой заказа в RetailCRM.

## Обновление

Обновите каталог `retailcrm` в Codex или `retailcrm-plugin` в Claude Code, затем обновите установленный плагин через меню управления плагинами клиента.

Версия пакета и происхождение выпуска указаны в `release-manifest.json`. Архив соответствующей версии доступен в [GitHub Releases](https://github.com/retailcrm/mcp-plugin/releases).

## Лицензия

Проект распространяется по лицензии [MIT](LICENSE).
