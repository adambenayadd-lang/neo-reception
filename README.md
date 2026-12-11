# neo-reception

**A customer-facing AI receptionist powered by Grok.** It answers your business phone number and WhatsApp, calls or messages every new web lead back within minutes, qualifies them with your own questions, and sends you a clean summary on WhatsApp. You change how it behaves by simply chatting with it.

Personal agents like Grok Bot work *for you*. neo-reception works *with your customers*: it is the front desk of a small business, in French, Dutch and English, on European numbers.

![How neo-reception works](docs/flow.png)

Built by [Neovoice](https://neovoice-agency.com) (Brussels), extracted from the platform we run for small businesses. Standard library only: no framework, no SDK.

## What it does

- **Web lead form** in French, Dutch and English. The lead chooses *call me* or *WhatsApp me*.
- **Speed to lead**: the agent calls the lead back, or writes on WhatsApp, as soon as the form is sent.
- **Qualification**: it asks your questions one at a time (what, where, size, timeline, other agency...), answers questions from your business info, never invents prices, and always says it is an AI.
- **Inbound calls and WhatsApp**: the same agent answers customers who call your Twilio number or write on WhatsApp.
- **Owner vs public**: only the owner's numbers can give orders. Everyone else can only be answered and qualified.
- **Settings by conversation**: the owner writes *"we are open on Saturdays too"* or *"also ask for their budget"* on WhatsApp, and the agent updates its own settings.
- **Summaries**: every qualified contact lands on the owner's WhatsApp, with the answers and the next step.
- **Safe webhooks**: Twilio signatures are verified; the form has a spam trap.

<img src="docs/lead-form.png" width="360" alt="Lead form">

## Quick start

```bash
git clone https://github.com/adambenayadd-lang/neo-reception && cd neo-reception
cp .env.example .env                 # add your xAI and Twilio keys
cp business.example.json business.json   # describe your business and your questions
python -m neo_reception --business business.json
```

Then in the Twilio console, point your number to your server (it must be reachable over HTTPS, set as `PUBLIC_URL`):

| Twilio setting | URL |
|---|---|
| Voice, "A call comes in" | `POST {PUBLIC_URL}/voice` |
| WhatsApp sender, "When a message comes in" | `POST {PUBLIC_URL}/whatsapp` |

Your lead form is at `{PUBLIC_URL}/lead` (add `?lang=nl` or `?lang=en`). Link it from your website or ads.

## Configure your business

`business.json` is everything the agent knows and asks:

```json
{
  "name": "ImmoDemo",
  "trade": "real estate agency in Brussels",
  "languages": ["fr", "nl", "en"],
  "hours": "Monday to Friday, 9:00 to 18:00",
  "knowledge": "We sell and rent houses and flats in Brussels. Free valuation visits.",
  "qualification": ["Do you want to sell, buy or rent?", "Which municipality?", "What is your timeline?"],
  "rules": "Never give a price or a valuation."
}
```

The owner can change it later just by chatting with the agent on WhatsApp.

## Notes

- **Model**: set `XAI_MODEL` to a Grok model from your xAI console. Any OpenAI-compatible endpoint also works through `LLM_URL`.
- **WhatsApp rules**: a first message to someone who never wrote to you needs an approved WhatsApp template (`WA_TEMPLATE_SID`). Without one, set leads to *call me*, or let the lead message you first.
- **Owner summaries** are sent as normal WhatsApp messages: the owner should write to the number once a day (24-hour window), or use a template.
- **Voice** uses Twilio speech recognition and text-to-speech (`<Gather>` / `<Say>`), so it works with a Twilio account alone. For more natural voices, plug in a real-time voice provider.
- Data (leads and conversations) is stored as JSON files in `DATA_DIR`. Tell your customers how you use their data (GDPR).

## Tests

```bash
pip install pytest && pytest
```

The tests run the whole flow with a fake model and a fake Twilio: form → WhatsApp → qualification → owner summary, phone turns, owner commands, spam trap and signatures.

## License

MIT © 2026 Adam Benayad / Neovoice Agency
