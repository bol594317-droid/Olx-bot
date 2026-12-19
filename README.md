import base64, json, os, requests
import telebot
from telebot import types

BOT_TOKEN = os.environ["BOT_TOKEN"].strip()
GH_TOKEN = os.environ["GH_TOKEN"].strip()          # Fine-grained PAT з правом Contents: Read & write на Olx-bot
GH_REPO = os.environ.get("GH_REPO", "bol594317-droid/Olx-bot")
GH_PATH = os.environ.get("GH_PATH", "searches.json")
GH_BRANCH = os.environ.get("GH_BRANCH", "main")

bot = telebot.TeleBot(BOT_TOKEN)
state = {}

CATEGORIES = {
    "🌐 Усі рубрики OLX": "https://www.olx.ua/uk/list/?search%5Border%5D=created_at:desc",
    "Дитячий світ": "https://www.olx.ua/uk/detskiy-mir/?search%5Border%5D=created_at:desc",
    "Авто": "https://www.olx.ua/uk/transport/?search%5Border%5D=created_at:desc",
    "Електроніка": "https://www.olx.ua/uk/elektronika/?search%5Border%5D=created_at:desc",
    "Мода і стиль": "https://www.olx.ua/uk/moda-i-stil/?search%5Border%5D=created_at:desc",
    "Хобі, відпочинок і спорт": "https://www.olx.ua/uk/hobbi-otdyh-i-sport/?search%5Border%5D=created_at:desc",
}

def gh_get_file():
    url = f"https://api.github.com/repos/{GH_REPO}/contents/{GH_PATH}?ref={GH_BRANCH}"
    r = requests.get(url, headers={"Authorization": f"Bearer {GH_TOKEN}"}, timeout=20)
    if r.status_code == 404:
        return {"presets": {}}, None
    r.raise_for_status()
    data = r.json()
    content = json.loads(base64.b64decode(data["content"]).decode("utf-8"))
    return content, data["sha"]

def gh_save_file(content, sha, message="Add search from Telegram bot"):
    url = f"https://api.github.com/repos/{GH_REPO}/contents/{GH_PATH}"
    raw = json.dumps(content, ensure_ascii=False, indent=2).encode("utf-8")
    payload = {
        "message": message,
        "content": base64.b64encode(raw).decode("utf-8"),
        "branch": GH_BRANCH,
    }
    if sha:
        payload["sha"] = sha
    r = requests.put(url, headers={"Authorization": f"Bearer {GH_TOKEN}"}, json=payload, timeout=20)
    r.raise_for_status()

def main_kb():
    kb = types.ReplyKeyboardMarkup(resize_keyboard=True)
    kb.row("➕ Додати пошук", "📋 Мої пошуки")
    kb.row("⚡ Запустити перевірку")
    return kb

@bot.message_handler(commands=["start"])
def cmd_start(m):
    bot.send_message(m.chat.id, "Ололохи UA Пошук 2026 — меню готове:", reply_markup=main_kb())

@bot.message_handler(func=lambda m: m.text == "➕ Додати пошук")
def add_start(m):
    kb = types.ReplyKeyboardMarkup(resize_keyboard=True, one_time_keyboard=True)
    names = list(CATEGORIES.keys())
    for i in range(0, len(names), 2):
        kb.row(*names[i:i+2])
    kb.row("❌ Скасувати")
    state[m.chat.id] = {"step": "cat"}
    bot.send_message(m.chat.id, "Крок 1. Обери розділ OLX:", reply_markup=kb)

@bot.message_handler(func=lambda m: state.get(m.chat.id, {}).get("step") == "cat")
def add_cat(m):
    if m.text == "❌ Скасувати":
        state.pop(m.chat.id, None)
        bot.send_message(m.chat.id, "Скасовано.", reply_markup=main_kb())
        return
    if m.text not in CATEGORIES:
        bot.send_message(m.chat.id, "Натисни кнопку розділу нижче.")
        return
    state[m.chat.id] = {"step": "query", "cat": m.text}
    bot.send_message(m.chat.id, "Крок 2. Напиши ключові слова через кому (наприклад: lego, лего):", reply_markup=types.ReplyKeyboardRemove())

@bot.message_handler(func=lambda m: state.get(m.chat.id, {}).get("step") == "query")
def add_query(m):
    st = state[m.chat.id]
    st["include"] = [x.strip().lower() for x in m.text.split(",") if x.strip()]
    st["step"] = "price"
    bot.send_message(m.chat.id, "Крок 3. Ціна мін-макс (наприклад: 300-8000 або 0-0):")

@bot.message_handler(func=lambda m: state.get(m.chat.id, {}).get("step") == "price")
def add_price(m):
    st = state.pop(m.chat.id)
    try:
        p_min, p_max = [int(x.strip()) for x in m.text.split("-", 1)]
    except Exception:
        p_min, p_max = 0, 999999

    data, sha = gh_get_file()
    presets = data.setdefault("presets", {})
    key = f"search_{len(presets) + 1}"
    base_url = CATEGORIES[st["cat"]]
    q_slug = "-".join(st["include"][:1])
    url = base_url.replace("/?", f"/q-{q_slug}/?") if q_slug and "/list/" in base_url else base_url

    presets[key] = {
        "enabled": True,
        "label": f"{st['cat']} ({', '.join(st['include']) or 'усе'})",
        "urls": [url],
        "allowed_categories": [],
        "include": st["include"],
        "exclude": ["оренда", "прокат", "коробка"],
        "min_price": p_min,
        "max_price": p_max if p_max > 0 else 999999,
        "allow_negotiable": False,
    }
    gh_save_file(data, sha, f"Add {key} from Telegram")
    bot.send_message(m.chat.id, f"✅ Збережено в GitHub: {presets[key]['label']}", reply_markup=main_kb())

@bot.message_handler(func=lambda m: m.text == "📋 Мої пошуки")
def my_searches(m):
    data, _ = gh_get_file()
    presets = data.get("presets", {})
    if not presets:
        bot.send_message(m.chat.id, "Пошуків ще немає.", reply_markup=main_kb())
        return
    lines = [f"• {cfg.get('label', k)} ({cfg.get('min_price', 0)}–{cfg.get('max_price', 0)} грн)" for k, cfg in presets.items()]
    bot.send_message(m.chat.id, "\n".join(lines), reply_markup=main_kb())

@bot.message_handler(func=lambda m: m.text == "⚡ Запустити перевірку")
def trigger_workflow(m):
    url = f"https://api.github.com/repos/{GH_REPO}/actions/workflows/olx_watch.yml/dispatches"
    r = requests.post(
        url,
        headers={"Authorization": f"Bearer {GH_TOKEN}", "Accept": "application/vnd.github+json"},
        json={"ref": GH_BRANCH},
        timeout=20,
    )
    msg = "🚀 Запустив OLX Console Watch у GitHub Actions." if r.status_code in (201, 204) else f"⚠️ Помилка запуску: {r.status_code}"
    bot.send_message(m.chat.id, msg, reply_markup=main_kb())

bot.infinity_polling(skip_pending=True)
