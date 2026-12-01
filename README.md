# بوت ديسكورد (أوامر سلاش)

## الأوامر
**إدارة:** /ban /unban /kick /mute /unmute /lock /unlock /lock-list /warn /warn-config /warnings /jail /unjail /clear /setlog /backup
**نقاط:** /points /rank /rankcard /top /transfer /shop /shop-add /shop-remove /buy (النقاط بتتجمع من الرسايل، مرة كل دقيقة)
**تذاكر:** /ticket-setup /ticket-config
**جيف أواي ورتب:** /giveaway /giveaway-reroll /roles-setup
**إعدادات:** /welcome /leave /suggest-setup /suggest /autoresponder /embed /language

## التشغيل
1. ارفع الملفات على GitHub (repo خاص Private). متحطش التوكن في الكود.
2. في موقع الاستضافة (Render مثلا): New → Web Service → اربط الـ repo.
   - Build: `pip install -r requirements.txt`
   - Start: `python bot.py`
   - Environment: ضيف متغير `DISCORD_TOKEN` وحط فيه توكن البوت (من Developer Portal → Bot → Reset Token).
   - اختياري: `GUILD_ID` = ID السيرفر عشان الأوامر تظهر فورا.
3. في Developer Portal فعّل الـ Intents: Server Members و Message Content.
4. أول ما يشتغل اكتب / في السيرفر وهتلاقي الأوامر.

## ملاحظات
- الاستضافة المجانية ساعات بتفصل أو بتنام، و SQLite بتتمسح لما الخدمة تتعمل من جديد (النقاط والإعدادات). للثبات: VPS رخيص أو Disk دائم وحط `DB_PATH` عليه.
- ظبط رتبة البوت فوق الرتب اللي هيديها أو يشيلها.
- مش موجود: الموسيقى، الداشبورد، النسخ الاحتياطي الكامل للرسايل، كارت الرتبة كصورة (بدلها Embed).
