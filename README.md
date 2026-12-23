Xərc əlavə etmə forması
<img width="720" height="900" alt="download" src="https://github.com/user-attachments/assets/d9dcba83-6edc-4d7a-a135-fd5bdac861ed" />

React Native və Expo ilə hazırlanmış sadə xərc qeydiyyatı nümunəsi. Layihə Dərs 9 — Formalar və klaviatura mövzularını təkrarlamaq üçün nəzərdə tutulub.

## Funksiyalar

- Xərcin adını və məbləğini daxil etmə
- Ərzaq, Nəqliyyat və Əyləncə kateqoriyalarından birini seçmə
- Ad, məbləğ və kateqoriya üçün validasiya
- Səhvləri müvafiq sahənin altında göstərmə
- Uğurlu əlavə zamanı təsdiq bildirişi və formanın təmizlənməsi
- Klaviatura açıqkən formadan istifadə etmək üçün `KeyboardAvoidingView`, `ScrollView` və `keyboardShouldPersistTaps` tətbiqi

## Tələblər

- Node.js və npm
- Android emulator, iOS simulator və ya Expo Go quraşdırılmış telefon

## Quraşdırma və başladılma

Layihə qovluğunda terminal açın və əmrləri ardıcıl icra edin:

```bash
npm install
npx expo start
```

Android emulatorda açmaq üçün Expo terminalında `a` düyməsini basın. Telefonda Expo Go ilə terminalda göstərilən QR kodu skan edin. Kompüter və telefon eyni Wi-Fi şəbəkəsində olmalıdır.

## Layihə faylları

- `App.tsx` — xərc forması, kateqoriya seçimi və validasiya
- `app.json` — Expo layihə sazlamaları
- `package.json` — layihə asılılıqları və skriptlər
- `tsconfig.json` — TypeScript sazlamaları

## Texnologiyalar

- Expo SDK 54
- React 19
- React Native 0.81
- TypeScript
