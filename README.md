# ИИ-ИДЕИ MCP & REST API Gateway (`ai-idei-hub`) — 152-ФЗ ПД-Щит и точные расчёты РФ на Decimal
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-dpa120676-hue-ai-idei-mcp-hub-84ef70aa/badge.svg)](https://www.tensorblock.co/mcp/servers/github-dpa120676-hue-ai-idei-mcp-hub-84ef70aa)


> **EN Summary:** Public client configuration & documentation kit for **AI-IDEI Hub** ([https://ai-idei.ru/mcp/](https://ai-idei.ru/mcp/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir)) — a Russia-hosted **Model Context Protocol (MCP)** & **REST API** gateway providing reversible in-memory PII redaction (`152-FZ`) prior to external LLM calls and deterministic `Python Decimal` calculators for 2026 Russian VAT (`22% / 7% / 5%`), `115-FZ` bank compliance, Civil Code penalties (`Art. 330 / 395`), `44-FZ` public procurement, logistics volumetric weight, and `.xlsx` construction BOQ (`KS-2`) verification.

Публичный клиентский комплект подключения серверного шлюза **`agent-api-hub`** платформы [https://ai-idei.ru/mcp/](https://ai-idei.ru/mcp/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir) по протоколу **Model Context Protocol (MCP)** и **REST API**.

- **Страна размещения сервера и обработки данных:** Российская Федерация (`ai-idei.ru`).
- **Точность расчётов:** детерминированная арифметика `Python Decimal` до копейки (без галлюцинаций и ошибок округления `float` в языковых моделях).
- **Защита персональных данных (152-ФЗ ПД-Щит):** обратимая замена ФИО, ИНН, СНИЛС, телефонов, e-mail, паспортов и банковских реквизитов на токены (`[FIO_1]`, `[INN_1]`) в оперативной памяти сервера до передачи текста во внешние ИИ-модели, без сохранения исходных ПД в базе шлюза.

---

## Быстрое подключение в MCP-клиентах (Claude Desktop, Cursor, Windsurf, Cline, Open WebUI)

Скопируйте `mcp-config.example.json` в настройки вашего MCP-клиента и подставьте API-ключ из личного кабинета [https://ai-idei.ru/](https://ai-idei.ru/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir):

```json
{
  "mcpServers": {
    "ai-idei-hub": {
      "url": "https://agent-api-hub.m.ai-idei.ru/mcp/v1",
      "headers": {
        "Authorization": "Bearer YOUR_AI_IDEI_API_KEY"
      }
    }
  }
}
```

## 5 пакетов инструментов шлюза (`MCP Tools` / `REST`)

| Пакет | Инструменты MCP / REST | Что решает |
|---|---|---|
| **`pd-shield-152fz`** | `pd_shield_redact`, `pd_shield_restore` | Обратимое маскирование ПД по 152-ФЗ в оперативной памяти до отправки писем, таблиц и договоров в LLM. |
| **`buh-nds2026-115fz`** | `calc_nds_2026`, `check_usn_ausn_threshold`, `audit_payment_115fz`, `check_requisites_54_1` | Расчёт и выделение НДС `22 % / 7 % / 5 %` (с перехватом старых `20 %`), лимиты УСН `20 млн ₽` и АУСН `60 млн ₽`, аудит назначений платежей под `115-ФЗ` и контрольные разряды ИНН/ОГРН/БИК+р/с. |
| **`yurist-tendery-rf`** | `calc_neustoyka_gk`, `check_44fz_deadlines_bg` | Построчный расчёт неустойки (`ст. 330 / ст. 395 ГК РФ`) со скользящим вычетом частичных оплат и фильтром незаконного НДС на пени; антидемпинг `ст. 37`, рабочие дни приёмки/оплаты и срок независимой гарантии (`+1 мес.`) по `44-ФЗ`. |
| **`stroika-smeta-audit`** | `audit_smeta_rows`, `check_xlsx_formula_safety` | Построчный пересчёт строительных смет, ВОР и актов КС-2 с НР/СП и НДС `22 %`, перехват опасных формул Excel (`WEBSERVICE`, `DDE`, `#REF!`). |
| **`tendery-logistika-snab`** | `calc_tender_logistics_margin` | Расчёт платного объёмного веса с жёсткой упаковкой (`+28 %`), страховки `0,15 %`, налогов и точки безубыточности тендерной заявки. |

## Открытые онлайн-калькуляторы и справочник 2026 без регистрации и ключа

Проверить расчётное ядро прямо в браузере бесплатно, без регистрации и без трекеров (доступна также бескуковая встройка `?embed=1` на свой сайт):
- Все 13 открытых инструментов на `Decimal`: [https://ai-idei.ru/instrumenty/](https://ai-idei.ru/instrumenty/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir)
- Интерактивный справочник ставок, порогов и сроков бизнеса РФ 2026: [https://ai-idei.ru/spravochnik/](https://ai-idei.ru/spravochnik/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir)
- Калькулятор НДС 22 % и порога УСН 20 млн ₽: [https://ai-idei.ru/instrumenty/nds-2026-usn/](https://ai-idei.ru/instrumenty/nds-2026-usn/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir)
- Радар формулировок платежей под 115-ФЗ и контрольные разряды ИНН/ОГРН/БИК: [https://ai-idei.ru/instrumenty/platezh-115fz-radar/](https://ai-idei.ru/instrumenty/platezh-115fz-radar/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir) · [https://ai-idei.ru/instrumenty/proverka-inn-ogrn-bik-rs/](https://ai-idei.ru/instrumenty/proverka-inn-ogrn-bik-rs/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir)
- Калькулятор неустойки и ст. 395 ГК РФ: [https://ai-idei.ru/instrumenty/neustoyka-395-gk/](https://ai-idei.ru/instrumenty/neustoyka-395-gk/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir)
- Антидемпинг, срок гарантии (+1 мес.) и рабочие дни оплаты по 44-ФЗ: [https://ai-idei.ru/instrumenty/antidemping-bg-44fz/](https://ai-idei.ru/instrumenty/antidemping-bg-44fz/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir) · [https://ai-idei.ru/instrumenty/sroki-priemki-oplaty-44fz/](https://ai-idei.ru/instrumenty/sroki-priemki-oplaty-44fz/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir)
- Построчный пересчёт сметы (НР, СП, НДС 22 %) и платный вес с обрешёткой: [https://ai-idei.ru/instrumenty/pereschet-smety-nr-sp-nds22/](https://ai-idei.ru/instrumenty/pereschet-smety-nr-sp-nds22/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir) · [https://ai-idei.ru/instrumenty/platnyj-ves-obreshetka/](https://ai-idei.ru/instrumenty/platnyj-ves-obreshetka/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir)
- Демо-обезличиватель ПД по 152-ФЗ в памяти: [https://ai-idei.ru/instrumenty/obezlichivanie-152fz/](https://ai-idei.ru/instrumenty/obezlichivanie-152fz/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir)
- Отраслевые решения для предприятий и 1С: [https://ai-idei.ru/resheniya/](https://ai-idei.ru/resheniya/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir)
- Документация REST & MCP API: [https://ai-idei.ru/mcp/](https://ai-idei.ru/mcp/?utm_source=github&utm_medium=referral&utm_campaign=b2d_mcp_dir)

---

> **Важно (дисклеймер помощника):** шлюз и расчётные инструменты работают как инженерно-справочные помощники. Итоговую проверку документов, налоговых ставок, условий контрактов и прав доступа перед практическим применением выполняет специалист пользователя.
