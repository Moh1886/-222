# 📊 تطبيق أسعار الذهب والعملات

تطبيق ويب حديث لعرض وإدارة أسعار الذهب والعملات باستخدام React و Flask.

## 🎯 المميزات

- ✨ عرض أسعار الذهب بعيارات مختلفة (24، 22، 21، 18، 14 قيراط)
- 💱 عرض أسعار العملات مع أسعار الشراء والبيع
- 🔐 لوحة تحكم إدارية محمية بكلمة مرور
- 🔄 تحديث فوري للأسعار كل 30 ثانية
- 📱 واجهة مستخدم متجاوبة وحديثة
- 🌍 واجهة باللغة العربية

## 🚀 البدء السريع

### المتطلبات
- Python 3.8+
- Node.js 14+
- npm

### تثبيت الخادم الخلفي (Backend)

```bash
cd backend
pip install -r requirements.txt
python app.py
```

الخادم سيعمل على `http://localhost:5000`

### تثبيت تطبيق React (Frontend)

```bash
cd frontend
npm install
npm run dev
```

التطبيق سيعمل على `http://localhost:3000`

## 🔑 بيانات تسجيل الدخول الافتراضية

**للوحة التحكم الإدارية:**
- المستخدم: `admin`
- كلمة المرور: `adminpass`

⚠️ **تحذير:** غير بيانات الدخول هذه في بيئة الإنتاج!

## 📁 هيكل المشروع

```
يييي/
├── backend/
│   ├── app.py              # تطبيق Flask الرئيسي
│   ├── requirements.txt     # التبعيات المطلوبة
│   └── database.db         # قاعدة البيانات (يتم إنشاؤها تلقائياً)
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── GoldPrices.jsx      # مكون عرض أسعار الذهب
│   │   │   ├── CurrencyPrices.jsx  # مكون عرض أسعار العملات
│   │   │   └── AdminPanel.jsx      # مكون لوحة التحكم
│   │   ├── App.jsx         # المكون الرئيسي
│   │   ├── App.css         # الأنماط الرئيسية
│   │   └── main.jsx        # نقطة الدخول
│   ├── index.html          # ملف HTML الرئيسي
│   ├── vite.config.js      # إعدادات Vite
│   └── package.json        # التبعيات
```

## 📡 API Endpoints

### العامة
- `GET /api/gold_prices` - جلب جميع أسعار الذهب
- `GET /api/currency_prices` - جلب جميع أسعار العملات

### الإدارية (تتطلب مصادقة)
- `POST /api/admin/login` - تسجيل الدخول
- `POST /api/admin/gold_prices` - إضافة سعر ذهب
- `PUT /api/admin/gold_prices/<id>` - تعديل سعر ذهب
- `DELETE /api/admin/gold_prices/<id>` - حذف سعر ذهب
- `POST /api/admin/currency_prices` - إضافة سعر عملة
- `PUT /api/admin/currency_prices/<id>` - تعديل سعر عملة
- `DELETE /api/admin/currency_prices/<id>` - حذف سعر عملة

## 🎨 تقنيات المستخدمة

- **Frontend:** React + Vite + Axios + CSS3
- **Backend:** Flask + SQLAlchemy + SQLite
- **المصادقة:** Flask-Login + Werkzeug

## 📝 الملاحظات

- البيانات المحفوظة في ملف `database.db` داخل مجلد backend
- جميع الأسعار تحتفظ بسجل الوقت للمراجعة
- يمكن إضافة وتعديل وحذف الأسعار من لوحة التحكم
- الواجهة تتحدث تلقائياً كل 30 ثانية لجلب أحدث الأسعار

## 🤝 المساهمة

يمكنك حرية تطوير وتحسين المشروع حسب احتياجاتك!

## 📄 الترخيص

هذا المشروع مفتوح المصدر ومتاح للاستخدام الحر.
