import os
import asyncio
import uuid  # لإنشاء أسماء ملفات فريدة
from telegram import Update
from telegram.constants import ParseMode
from telegram.ext import Application, MessageHandler, filters, ContextTypes
import google.generativeai as genai
from gtts import gTTS

# 1. إعداد Gemini
# نصيحة: يفضل وضع المفاتيح في ملف .env للأمان
GENAI_API_KEY = "ضع_هنا_مفتاح_GEMINI_API"
genai.configure(api_key=GENAI_API_KEY)
model = genai.GenerativeModel('gemini-1.5-flash')

# 2. إعداد توكن تليجرام
TELEGRAM_TOKEN = 'ضع_هنا_توكن_BOTFATHER'

async def handle_message(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_text = update.message.text
    chat_id = update.message.chat_id

    # إرسال حالة "يتم الآن المعالجة"
    status_msg = await update.message.reply_text("جاري التفكير... ⏳")

    try:
        # طلب الرد من Gemini
        response = model.generate_content(user_text)
        bot_reply = response.text

        # 3. التحقق مما إذا كان المستخدم يريد صوتاً
        # قمت بتحسين الشرط ليشمل كلمات أكثر
        voice_keywords = ["صوت", "انطق", "تكلم", "audio", "voice"]
        if any(word in user_text.lower() for word in voice_keywords):
            # إنشاء اسم ملف فريد باستخدام uuid
            file_path = f"voice_{uuid.uuid4().hex}.mp3"
            
            # تحويل النص لصوت (تم زيادة الحد لـ 250 حرف ليكون مفيداً أكثر)
            clean_text_for_tts = bot_reply[:250].replace("*", "").replace("#", "")
            tts = gTTS(text=clean_text_for_tts, lang='ar')
            tts.save(file_path)
            
            # إرسال الملف الصوتي
            with open(file_path, 'rb') as audio:
                await context.bot.send_voice(chat_id=chat_id, voice=audio, caption="الرد الصوتي 🎙")
            
            # حذف الملف بعد الإرسال لتنظيف السيرفر
            os.remove(file_path)

        # 4. إرسال الرد النصي (مع مراعاة طول الرسالة)
        if len(bot_reply) > 4000:
            for i in range(0, len(bot_reply), 4000):
                await context.bot.send_message(chat_id=chat_id, text=bot_reply[i:i+4000])
        else:
            await status_msg.edit_text(bot_reply, parse_mode=ParseMode.MARKDOWN)

    except Exception as e:
        print(f"Error: {e}")
        await status_msg.edit_text(f"❌ عذراً، حدث خطأ أثناء المعالجة.\nالسبب: {str(e)[:100]}")

# تشغيل البوت
def main():
    # بناء التطبيق
    app = Application.builder().token(TELEGRAM_TOKEN).build()

    # إضافة معالج الرسائل النصية
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_message))

    print("✅ البوت يعمل الآن بنجاح...")
    app.run_polling()

if __name__ == '__main__':
    main()# Ahmed-
AI Telegram bot using Python + OpenAI with memory, gems system, and voice replies.
