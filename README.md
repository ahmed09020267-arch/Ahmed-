import os
import uuid
from telegram import Update
from telegram.ext import Application, MessageHandler, filters, ContextTypes
import google.generativeai as genai
from gtts import gTTS

GENAI_API_KEY = os.getenv("GENAI_API_KEY")
TELEGRAM_TOKEN = os.getenv("TELEGRAM_TOKEN")

genai.configure(api_key=GENAI_API_KEY)
model = genai.GenerativeModel('gemini-1.5-flash')

async def handle_message(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not update.message:
        return

    user_text = update.message.text
    chat_id = update.message.chat_id

    msg = await update.message.reply_text("جاري التفكير... ⏳")

    try:
        response = model.generate_content(user_text)

        if response and getattr(response, "text", None):
            bot_reply = response.text
        else:
            bot_reply = "ما قدرت أرد 😅"

        if "صوت" in user_text:
            file = f"voice_{uuid.uuid4().hex}.mp3"
            clean = bot_reply[:200].replace("*", "").replace("#", "")
            tts = gTTS(text=clean, lang='ar')
            tts.save(file)

            with open(file, 'rb') as audio:
                await context.bot.send_voice(chat_id=chat_id, voice=audio)

            os.remove(file)

        await msg.edit_text(bot_reply)

    except Exception as e:
        await msg.edit_text(f"❌ خطأ: {str(e)[:100]}")

def main():
    app = Application.builder().token(TELEGRAM_TOKEN).build()
    app.add_handler(MessageHandler(filters.TEXT, handle_message))
    print("Bot started ✅")
    app.run_polling()

if __name__ == "__main__":
    main()
