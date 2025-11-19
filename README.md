Laravel প্রজেক্ট তৈরি করার শুরু থেকে শেষ পর্যন্ত **সব দরকারি কমান্ডগুলো** নিচে সাজানোভাবে দেওয়া হলো।

---

# ✅ **Laravel প্রজেক্ট তৈরি – Complete Command List**

## **1. Composer ইন্সটল আছে কিনা চেক**

```bash
composer -V
```

---

## **2. Laravel প্রজেক্ট তৈরি**

### **নতুন Laravel প্রজেক্ট তৈরি**

```bash
composer create-project laravel/laravel project-name
```

অথবা (Laravel Installer থাকলে)

```bash
laravel new project-name
```

---

## **3. প্রজেক্ট ফোল্ডারে প্রবেশ**

```bash
cd project-name
```

---

## **4. Laravel ডেভেলপমেন্ট সার্ভার চালু করা**

```bash
php artisan serve
```

---

# 🔧 **Database সেটআপ**

## **5. `.env` ফাইল কপি (যদি example থাকে)**

```bash
cp .env.example .env
```

## **6. অ্যাপ key generate**

```bash
php artisan key:generate
```

---

# 🗃️ **Migration / Seeder / Model / Controller কমান্ডগুলো**

## **7. Migration তৈরি**

```bash
php artisan make:migration create_users_table
```

Migration চালানো:

```bash
php artisan migrate
```

Migration রোলব্যাক:

```bash
php artisan migrate:rollback
```

---

## **8. Model তৈরি**

```bash
php artisan make:model Post
```

Model + Migration একসাথে:

```bash
php artisan make:model Post -m
```

---

## **9. Controller তৈরি**

Simple controller:

```bash
php artisan make:controller PostController
```

Resource controller:

```bash
php artisan make:controller PostController --resource
```

---

## **10. Seeder তৈরি**

```bash
php artisan make:seeder UsersTableSeeder
```

Seeder রান:

```bash
php artisan db:seed
```

Seeder + Migration reset:

```bash
php artisan migrate:fresh --seed
```

---

# ⚙️ **Route / Cache / Config Maintenance Commands**

## **11. Cache clear**

```bash
php artisan cache:clear
```

## **12. Config clear & cache**

```bash
php artisan config:clear
php artisan config:cache
```

## **13. Route cache & clear**

```bash
php artisan route:cache
php artisan route:clear
```

## **14. View clear**

```bash
php artisan view:clear
```

---

# 🧼 **Optimization**

```bash
php artisan optimize
```

---

# 🔐 **Auth Scaffolding (Laravel Breeze / Jetstream)**

## **15. Breeze (Simple Auth UI)**

```bash
composer require laravel/breeze --dev
php artisan breeze:install
npm install
npm run dev
```

## **16. Jetstream (Advanced Auth)**

```bash
composer require laravel/jetstream
php artisan jetstream:install livewire
npm install
npm run dev
```

---

# 🔧 **NPM / Vite Commands**

## **17. Frontend Dependencies**

```bash
npm install
npm run dev
npm run build
```

---

# 🖥️ **Server Commands (Local/Production)**

## **18. Local server**

```bash
php artisan serve
```

## **19. Queue worker**

```bash
php artisan queue:work
```

## **20. Schedule run (Testing)**

```bash
php artisan schedule:run
```
