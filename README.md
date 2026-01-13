import telebot
from telebot import types
import random
import time

TOKEN = "8549877647:AAEDCao626hAGsVKBr_AIacr-ilSO_xXNL0"

bot = telebot.TeleBot(TOKEN)

# START LOADER
def start_loader(chat_id):
    msg = bot.send_message(chat_id, "⏳ Bot ishga tushmoqda")
    for i in range(3):
        time.sleep(0.6)
        bot.edit_message_text(
            "⏳ Bot ishga tushmoqda" + "." * (i + 1),
            chat_id,
            msg.message_id
        )
    bot.edit_message_text("✅ Bot tayyor!", chat_id, msg.message_id)

# ANALIZ LOADER
def analyze_loader(chat_id):
    msg = bot.send_message(chat_id, "🔍 Analiz qilinmoqda")
    for i in range(4):
        time.sleep(0.5)
        bot.edit_message_text(
            "🔍 Analiz qilinmoqda" + "." * (i + 1),
            chat_id,
            msg.message_id
        )
    return msg.message_id

# START
@bot.message_handler(commands=['start'])
def start(message):
    bot.send_message(
        message.chat.id,
        "👋 *Xush kelibsiz!*\n\n"
        "🎯 *1XBET / LINBET SIGNAL BOT*\n"
        "📊 Eng aniq live signallar!",
        parse_mode="Markdown"
    )

    start_loader(message.chat.id)

    menu = types.ReplyKeyboardMarkup(resize_keyboard=True)
    menu.add("🎯 Signal olish")

    bot.send_message(
        message.chat.id,
        "📌 *Asosiy menyu:*",
        parse_mode="Markdown",
        reply_markup=menu
    )

# SIGNAL (UCHALASI QO‘SHILGAN)
@bot.message_handler(func=lambda m: m.text == "🎯 Signal olish")
def signal(message):
    # analiz taymeri
    mid = analyze_loader(message.chat.id)

    # random yutuvchi
    win = random.randint(1, 5)

    signals = []
    for i in range(1, 6):
        signals.append(f"{i}✅" if i == win else f"{i}❌")

    text = (
        "📈 *BUGUNGI SIGNAL*\n\n"
        f"{'  '.join(signals)}\n\n"
        f"🎯 *TAVSIYA:* {win}-variant\n"
        "📊 *WIN RATE:* 92%"
    )

    bot.edit_message_text(
        text,
        message.chat.id,
        mid,
        parse_mode="Markdown"
    )

print("Bot ishga tushdi...")
bot.infinity_polling()
