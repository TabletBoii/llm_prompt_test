Простой генератор промпта для исходящего, комплаентного голосового бота по взысканию задолженности.  
Инструмент создаёт **Markdown system prompt**, который инструктирует LLM сгенерировать **помеченный (tagged) сценарий звонка** и **структурированное JSON-резюме**.

## Содержание
- [Файлы](#файлы)
- [Требования](#требования)
  - [Создание и активация venv](#создание-и-активация-venv)
- [Схема входного JSON](#схема-входного-json)
- [Как это работает](#как-это-работает)
- [Запуск](#запуск)
- [Быстрая проверка](#быстрая-проверка)
- [Примечания](#примечания)

## Файлы
- `prompt_builder.py` — CLI-утилита для сборки `system_instruction.md` из JSON-контекста.
- `system_instruction.md` — итоговый системный промпт для LLM (генерируется).

## Требования
- Python 3.10.3+ (без внешних зависимостей).
- **Обязательно:** перед запуском **создайте и активируйте** виртуальное окружение (**venv**).

### Создание и активация venv

**Windows (PowerShell):**
```powershell
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
```

**macOS/Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

## Схема входного JSON
```json
{
  "debtor_name": "Viktor Pereira de Guzman",
  "total_amount": 2382,
  "extension_amount": 499,
  "currency": "PHP",
  "due_date": "2025-09-30",
  "days_overdue": 12,
  "payment_methods": ["GCash", "PayMaya", "Bank Transfer"],
  "callback_number": "+63 960 000-00-00",
  "language": "en-PH",
  "company_name": "MoneyDog",
  "assistant_name": "Mariel",
  "timezone": "Asia/Manila"
}
```

## Как это работает
Генератор подставляет ваши значения в тщательно составленный **system prompt**, который:
- задаёт **тон, правила комплаенса и локализацию**;
- требует ровно **шесть блоков/тегов в строгом порядке**;
- обязывает **произносить точные суммы и точную дату платежа**;
- фиксирует **структуру итогового JSON**:
  ```json
  {
    "result": "promise_to_pay | refuse | wrong_person | already_paid | voicemail",
    "refuse_reason": null,
    "agreed_payment_amount": null,
    "promised_date": null
  }
  ```

## Запуск
1. Подготовьте входной файл, например `data.json` (см. пример выше).
2. Сгенерируйте системный промпт:
   ```bash
   python prompt_builder.py --input data.json --output system_instruction.md
   ```
3. Откройте `system_instruction.md` и передайте его модели как **system message**.  
   Затем используйте тот же JSON как **контекст звонка** внутри промпта (генератор уже встраивает его в шаблон).

## Быстрая проверка
- В `system_instruction.md` присутствуют **шесть обязательных тегов** из раздела «Required Blocks» в нужном порядке.
- В разделе **Call Context** отображаются ваши значения (например, «PHP 2,382.00» и «September 30, 2025»).

## Примечания
- Промпт избегает угроз, юридического давления и чувствительных раскрытий для соответствия типовым стандартам взыскания — при необходимости адаптируйте под внутренние политики.
- Если требуются дополнительные уведомления (например, о записи разговора), добавьте их в раздел комплаенса шаблона.
