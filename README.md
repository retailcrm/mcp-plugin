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

## Подключение через OAuth

Плагин уже содержит конфигурацию MCP-сервера. Для подключения вашей учётной записи RetailCRM:

1. Откройте `/mcp` в новой сессии и выберите сервер RetailCRM.
2. Пройдите вход в браузере, выберите нужную CRM, подтвердите подключение и выполните 2FA, если она требуется.
3. Вернитесь в клиент, убедитесь, что MCP подключён, и отправьте [проверочный запрос](#проверочный-запрос).

OAuth должен быть доступен в выбранной CRM. Подключение работает с правами вашего пользователя. Для перехода на другую CRM выйдите из MCP-подключения в клиенте и выполните авторизацию заново.

### Standalone-подключение через OAuth

Если нужен только MCP-сервер, добавьте его вручную в выбранный клиент:

```bash
codex mcp add retailcrm_mcp --url https://mcp.rcrm-tech.ru/mcp
```

```bash
claude mcp add --transport http --scope user retailcrm_mcp https://mcp.rcrm-tech.ru/mcp
```

Завершите авторизацию в браузере через `/mcp`. При standalone-подключении доступны инструменты MCP, а skill `use-retailcrm` устанавливается вместе с плагином.

## Подключение по токену (PAT)

Этот способ подходит для персональных MCP-подключений, отдельных MCP-агентов и клиентов с авторизацией по токену.

Если у вас уже настроено подключение по PAT, можете продолжать им пользоваться. Для перехода на OAuth удалите ручное подключение и включите [MCP-сервер из плагина](#подключение-через-oauth).

Создайте [персональное MCP-подключение](https://docs.retailcrm.ru/users/ai/mcp/connection/#h-1) или подключение [отдельного MCP-агента](https://docs.retailcrm.ru/users/ai/mcp/connection/#h-2) в RetailCRM и скопируйте MCP URL и токен. Используйте токен с необходимыми правами и MCP URL, показанный в CRM.

Для клиентов командной строки задайте переменную окружения до запуска клиента:

```bash
export RETAILCRM_TOKEN="ваш-mcp-токен"
```

В PowerShell:

```powershell
$env:RETAILCRM_TOKEN = "ваш-mcp-токен"
```

Храните токен в настройках авторизации клиента или переменной окружения. Не добавляйте его в репозиторий или сообщения агенту.

### OpenAI Codex

Ручная конфигурация сервера с именем `retailcrm_mcp` имеет приоритет над конфигурацией из плагина. Добавьте или настройте её для PAT:

```bash
codex mcp add retailcrm_mcp --url https://mcp.rcrm-tech.ru/mcp --bearer-token-env-var RETAILCRM_TOKEN
```

### Claude Code

Если плагин установлен, отключите его встроенный MCP-сервер `plugin:retailcrm:retailcrm_mcp` через `/mcp`, чтобы использовать подключение по PAT вместе со skill. Добавьте отдельный сервер:

```bash
claude mcp add --transport http --scope user retailcrm_mcp https://mcp.rcrm-tech.ru/mcp \
  --header 'Authorization: Bearer ${RETAILCRM_TOKEN}'
```

Перезапустите клиент и проверьте подключение `retailcrm_mcp` через `/mcp`. Этот способ подключения доступен и без плагина.

## Подключение в других приложениях

### ChatGPT

Для пользовательских MCP-плагинов необходимы соответствующие возможности тарифа и разрешения рабочего пространства ChatGPT.

1. Откройте _Plugins → Add custom MCP server_ (или _Apps → Create_ в прежнем интерфейсе).
2. Укажите название `retailcrm_mcp`, MCP URL `https://mcp.rcrm-tech.ru/mcp` и авторизацию **OAuth**.
3. Создайте плагин, пройдите вход в браузере и выберите CRM. Убедитесь, что ChatGPT обнаружил инструменты сервера.
4. В новой беседе выберите подключение и отправьте [проверочный запрос](#проверочный-запрос).

[Подключение MCP-сервера в ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

### Алиса AI

Режим «Действуй!» доступен в России с опцией «Алиса Плюс».

1. Откройте [Алису AI](https://alice.yandex.ru/) и выберите _Действуй! → Плагины_. Нажмите **Новый плагин**.
2. Укажите название `retailcrm_mcp`, описание «Работа с заказами и клиентами RetailCRM» и адрес `https://mcp.rcrm-tech.ru/mcp`.
3. В разделе _Дополнительно_ выберите протокол **Streamable HTTP**, оставьте способ авторизации по умолчанию и нажмите **Создать**.
4. Подтвердите подключение, пройдите авторизацию RetailCRM в браузере и выберите CRM. Откройте новый чат в режиме «Действуй!» и отправьте [проверочный запрос](#проверочный-запрос).

Для [подключения по PAT](#подключение-по-токену-pat) в разделе _Дополнительно_ выберите способ авторизации **API-токен**, затем заполните поля:
   - **Имя HTTP-заголовка** — `Authorization`.
   - **Шаблон HTTP-заголовка** — `Bearer {token}` с фигурными скобками.
   - **Токен аккаунта** — токен MCP-подключения из RetailCRM.

[Справка Алисы AI](https://alice.yandex.ru/support/ru/assistant/chat/agent-act)

### Grok Bot

Для настройки нужно приложение Grok Bot для компьютера и подписка с доступом к нему. [Доступ и установка Grok Bot](https://docs.grok.com/grok-bot/get-started)

1. В Grok Bot откройте _Connect apps_ и выберите **Add a custom connector**.
2. В поле **Name** введите `retailcrm_mcp`. Выберите тип **Remote HTTPS** и укажите `https://mcp.rcrm-tech.ru/mcp` в поле **Server URL**. Оставьте поля заголовков и OAuth Client ID пустыми для автоматической авторизации.
3. Нажмите **Add plugin**, выберите авторизацию коннектора и завершите вход в браузере. В новом чате наберите `@`, выберите коннектор и отправьте [проверочный запрос](#проверочный-запрос).

Для [подключения по PAT](#подключение-по-токену-pat) при настройке добавьте HTTP-заголовок `Authorization` со значением `Bearer <токен>`.

[Справка Grok Bot](https://docs.grok.com/grok-bot/computer-and-apps#connect-an-app)

### Perplexity Computer

Пользовательские MCP-коннекторы доступны на тарифах Pro, Max и Enterprise. В рабочем пространстве Enterprise добавление коннекторов может разрешить администратор.

1. Откройте _Plugins → Add custom → Import plugin from GitHub_ и укажите `https://github.com/retailcrm/mcp-plugin`.
2. Убедитесь, что на странице плагина появились коннектор `retailcrm_mcp` и навык `use-retailcrm`.
3. Подключите коннектор и пройдите OAuth-авторизацию в браузере. В новой сессии Computer попросите применить навык к [проверочному запросу](#проверочный-запрос).

Для standalone-подключения откройте _Plugins → Add custom → Add MCP connector → Remote_, укажите `retailcrm_mcp` и `https://mcp.rcrm-tech.ru/mcp`, в разделе _Advanced_ выберите **Streamable HTTP** и **OAuth**. Для [PAT](#подключение-по-токену-pat) выберите **API Key** и вставьте токен без префикса `Bearer`.

Чтобы использовать skill с подключением по PAT, скачайте ZIP выпуска, упакуйте папку `skills/use-retailcrm` в отдельный ZIP и загрузите через _Plugins → Add custom → Upload plugin or skill_. Выберите вручную настроенный коннектор в новой сессии.

[Добавление MCP-коннектора](https://www.perplexity.ai/help-center/en/articles/13915507-adding-custom-remote-connectors) · [Импорт плагина](https://www.perplexity.ai/help-center/en/articles/2026100802-create-or-upload-a-custom-plugin)

### QwenWork (PAT)

Войдите в личное рабочее пространство QwenWork для Windows или macOS и получите [токен MCP-подключения](#подключение-по-токену-pat). [Скачать QwenWork](https://qwenwork.ai/download)

1. Откройте _Skills & extensions → Connectors → Add → Fill in Config Manually_.
2. Выберите **Streamable HTTP**. В поле **Server Name** введите `retailcrm_mcp`, в поле **Server URL** укажите MCP URL из RetailCRM.
3. Нажмите **Add Header**. В поле **Header** введите `Authorization`, в поле **Value** — `Bearer <токен>`. Вместо `<токен>` подставьте токен MCP-подключения. Нажмите **Add**.
4. В разделе _Mine → Custom_ убедитесь, что коннектор включён. Разверните его и проверьте список инструментов. Создайте задачу, выберите свой компьютер в меню места выполнения рядом с полем ввода и отправьте [проверочный запрос](#проверочный-запрос).

Чтобы добавить навык, скачайте ZIP плагина со страницы [GitHub Releases](https://github.com/retailcrm/mcp-plugin/releases) и распакуйте его. Откройте папку `skills` и упакуйте находящуюся в ней папку `use-retailcrm` целиком в отдельный ZIP. Затем откройте _Skills & extensions → Skills → Add → Upload skill_ и загрузите этот архив.

[Коннекторы QwenWork](https://docs.qwenwork.ai/desktop/connectors#custom-mcp-services) · [Навыки QwenWork](https://docs.qwenwork.ai/desktop/skills)

### ZCode

1. В ZCode откройте _Settings → MCP Servers_ и нажмите **New**.
2. На вкладке _Form_ выберите область **User** и тип **HTTP**. Укажите название `retailcrm_mcp` и URL `https://mcp.rcrm-tech.ru/mcp`. Оставьте поле **Headers (optional)** пустым.
3. Нажмите **Save**, выберите **Open authorization** для сервера и пройдите вход в браузере. В новой сессии отправьте [проверочный запрос](#проверочный-запрос).

Для [подключения по PAT](#подключение-по-токену-pat) укажите в **Headers (optional)** JSON `{"Authorization": "Bearer <токен>"}`.

Чтобы добавить навык, скопируйте [папку `use-retailcrm`](https://github.com/retailcrm/mcp-plugin/tree/main/skills/use-retailcrm) целиком в `~/.zcode/skills/`.

[Настройка MCP в ZCode](https://zcode.z.ai/en/docs/mcp-services) · [Навыки ZCode](https://zcode.z.ai/en/docs/skill)

### Kimi Code

1. Создайте или дополните `~/.kimi-code/mcp.json`:

   ```json
   {
     "mcpServers": {
       "retailcrm_mcp": {
         "url": "https://mcp.rcrm-tech.ru/mcp"
       }
     }
   }
   ```

2. Чтобы добавить навык, скопируйте [папку `use-retailcrm`](https://github.com/retailcrm/mcp-plugin/tree/main/skills/use-retailcrm) целиком в `~/.kimi-code/skills/`.
3. Запустите `kimi` и выполните `/mcp-config login retailcrm_mcp`. Пройдите вход в браузере, проверьте состояние подключения и отправьте [проверочный запрос](#проверочный-запрос).

Для [подключения по PAT](#подключение-по-токену-pat) добавьте в конфигурацию сервера поле `"bearerTokenEnvVar": "RETAILCRM_TOKEN"` и задайте эту переменную перед запуском `kimi` или `kimi web`.

[Настройка MCP в Kimi Code](https://www.kimi.com/code/docs/en/kimi-code-cli/customization/mcp) · [Kimi Code в браузере](https://www.kimi.com/code/docs/en/kimi-code-cli/guides/web.html)

### Qwen Code

1. Добавьте MCP-сервер:

   ```bash
   qwen mcp add --transport http retailcrm_mcp https://mcp.rcrm-tech.ru/mcp
   ```

2. Чтобы добавить навык, скопируйте [папку `use-retailcrm`](https://github.com/retailcrm/mcp-plugin/tree/main/skills/use-retailcrm) целиком в `~/.qwen/skills/`.
3. Запустите `qwen`, откройте `/mcp`, выберите `retailcrm_mcp` и выполните OAuth-авторизацию. После подключения отправьте [проверочный запрос](#проверочный-запрос).

Для [подключения по PAT](#подключение-по-токену-pat) задайте переменную окружения `RETAILCRM_TOKEN` и добавьте к команде `qwen mcp add` параметр `--header 'Authorization: Bearer ${RETAILCRM_TOKEN}'`.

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
