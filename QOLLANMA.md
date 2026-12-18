# "Struktur geologiya" ilovasini APK ko'rinishida olish

Kerak bo'ladi: **kompyuter**, **brauzer** (Chrome, Edge yoki boshqasi) va **elektron pochta**.
Kompyuterga hech qanday dastur o'rnatilmaydi. Hammasi **github.com** saytida bajariladi, ilova tayyor holga kelishi uchun taxminan 20–30 daqiqa ketadi.

---

## 1-qadam. GitHub'da ro'yxatdan o'tish
1. Brauzerning manzil qatoriga `github.com` deb yozib, **Enter** ni bosing.
2. O'ng yuqoridagi **Sign up** tugmasini bosing.
3. Email, parol va lotin harflaridagi taxallusni (masalan, `bekzod-geolog`) kiriting.
4. Pochtangizga kelgan kodni saytga yozing.

Akkauntingiz bo'lsa, **Sign in** tugmasi orqali kiring.

## 2-qadam. Yangi repozitoriy (loyiha papkasi) ochish
1. O'ng yuqoridagi **+** belgisini bosing va **New repository** ni tanlang.
2. **Repository name** maydoniga `StrukturGeologiya` deb yozing.
3. **Private** variantini belgilang. Bu muhim: loyihada ilovaning imzo kaliti saqlanadi.
4. Pastdagi yashil **Create repository** tugmasini bosing.

## 3-qadam. Fayllarni yuklash
1. Kompyuterda `StrukturGeologiya_loyiha.zip` faylini o'ng tugma bilan bosing va **Extract All / Hammasini chiqarish** ni tanlang.
2. Ochilgan `StrukturGeologiya` papkasiga **kiring**. Ichida `.github`, `app`, `content` papkalari va bir nechta fayl bo'lishi kerak.
3. GitHub sahifasida **uploading an existing file** havolasini bosing.
4. Papka ichidagi **hamma narsani** belgilang (**Ctrl + A**) va sichqoncha bilan brauzer oynasiga sudrab tashlang.
5. Yuklash tugashini kuting (taxminan 40 MB, bir necha daqiqa). Keyin pastdagi yashil **Commit changes** tugmasini bosing.
6. **Tekshiring:** repozitoriy sahifasida `.github`, `app`, `content` papkalari ko'rinishi kerak.

> **`.github` papkasi ko'rinmasa:** **Add file → Create new file** ni tanlang. Nom maydoniga `.github/workflows/build.yml` deb yozing (slash belgisi bilan). Matn maydoniga shu qo'llanma oxiridagi matnni nusxalab qo'ying va **Commit changes** ni bosing.

## 4-qadam. APK avtomatik yig'iladi
1. Repozitoriyning yuqori qismidagi **Actions** yorlig'ini bosing.
2. Agar sariq yoki yashil tugma ruxsat so'rasa (**I understand my workflows…**), uni bosing.
3. Ro'yxatda **APK yig'ish** paydo bo'ladi. Yo'q bo'lsa, chapdan **APK yig'ish** ni tanlab, o'ngdagi **Run workflow → Run workflow** ni bosing.
4. 5–10 daqiqa kuting. Sariq aylanayotgan belgi **yashil ✓** ga aylanadi.

## 5-qadam. APK'ni yuklab olish
**Eng oson yo'l:** repozitoriy sahifasining o'ng tomonidagi **Releases** bo'limini bosing va eng yuqoridagi **StrukturGeologiya.apk** faylini yuklab oling. Buni telefondan ham qilsa bo'ladi.

Yoki Actions orqali:
1. Yashil ✓ belgili qatorni bosing.
2. Sahifa pastidagi **Artifacts** bo'limida **StrukturGeologiya-APK** turadi. Shuni bosing.
3. Zip fayl yuklab olinadi. Uni oching: ichidagi **`StrukturGeologiya.apk`** tayyor ilova.

## 6-qadam. Telefonga o'rnatish
1. `StrukturGeologiya.apk` faylini telefonga o'tkazing: Telegram (o'zingizga yuborish), USB kabel yoki Google Drive orqali.
2. Telefonda faylni bosing. **"Noma'lum manbalardan o'rnatish"** ga ruxsat so'ralsa, ruxsat bering.
3. **O'rnatish** tugmasini bosing. Ilova menyuda **"Struktur geologiya"** nomi bilan paydo bo'ladi.

Talabalarga shu APK faylni Telegram orqali yuborish kifoya. Ilova internetsiz ishlaydi.

---

## Muammo chiqsa
- **Qizil ✗ belgisi chiqdi.** Qatorni bosing, so'ng qizil belgili qadamni oching. Oxirgi 20–30 qatorni rasmga olib (yoki nusxalab) Claude'ga yuboring.
- **Telefon "Ilova o'rnatilmadi" dedi.** Imzo kaliti har yig'ishda yangidan yaratiladi (repozitoriy ochiq bo'lgani uchun kalit unda saqlanmaydi). Shuning uchun yangi versiyani o'rnatishdan oldin eski "Struktur geologiya" ilovasini telefondan o'chiring.
- **Artifacts bo'limi bo'sh.** Yig'ish hali tugamagan yoki xato bilan tugagan. Yuqoridagi birinchi bandni ko'ring.

## Keyinchalik yangilash
1. `content/www_1.zip` va `content/www_2.zip` fayllarini yangilarini **Add file → Upload files** orqali yuklang. Nomlari bir xil bo'lsa, eskilarining o'rnini egallaydi.
2. `app/build.gradle` faylini oching (✏️ qalam belgisi) va `versionCode` raqamini 1 ga oshiring (masalan, 3 → 4). `versionName` ni ham o'zgartiring (masalan, '1.2' → '1.3').
3. **Commit changes** ni bosing. GitHub yangi APK'ni o'zi yig'adi. Telefonga o'rnatilganda u eski versiya ustidan yangilanadi.

ℹ️ Har yangi versiyani o'rnatishdan oldin eski ilovani telefondan o'chiring (imzo kaliti har yig'ishda yangi bo'ladi).

---

### `.github/workflows/build.yml` matni (faqat 3-qadamdagi holat uchun)
```yaml
name: APK yig'ish

on:
  push:
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - name: Loyihani olish
        uses: actions/checkout@v4

      - name: Java 17 o'rnatish
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Gradle o'rnatish
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Ilova mazmunini ochish
        run: |
          mkdir -p app/src/main/assets
          for z in content/*.zip; do unzip -q -o "$z" -d app/src/main/assets/; done
          test -f app/src/main/assets/www/index.html
          test -f app/src/main/assets/www/data.js
          echo "Slayd rasmlari: $(ls app/src/main/assets/www/img | wc -l)"

      - name: Imzo kalitini yaratish
        run: |
          PASS=$(openssl rand -hex 16)
          echo "::add-mask::$PASS"
          keytool -genkeypair -keystore "$RUNNER_TEMP/release.keystore" -alias strukturgeo \
            -keyalg RSA -keysize 2048 -validity 10000 -storetype PKCS12 \
            -storepass "$PASS" -keypass "$PASS" -dname "CN=Struktur Geologiya, O=TDTU, C=UZ"
          echo "SIGNING_KEYSTORE=$RUNNER_TEMP/release.keystore" >> "$GITHUB_ENV"
          echo "SIGNING_PASSWORD=$PASS" >> "$GITHUB_ENV"

      - name: APK yig'ish
        run: gradle assembleRelease --no-daemon --stacktrace

      - name: APK imzosini tekshirish
        run: |
          APK=app/build/outputs/apk/release/app-release.apk
          BT=$(ls -d "$ANDROID_HOME"/build-tools/* | sort -V | tail -1)
          "$BT/apksigner" verify --verbose "$APK"
          "$BT/aapt2" dump badging "$APK" | head -5
          cp "$APK" StrukturGeologiya.apk
          ls -lh StrukturGeologiya.apk

      - name: APK'ni yuklab olishga tayyorlash
        uses: actions/upload-artifact@v4
        with:
          name: StrukturGeologiya-APK
          path: StrukturGeologiya.apk
          if-no-files-found: error

      - name: APK'ni Releases sahifasiga joylash
        if: github.ref == 'refs/heads/main'
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          VER=$(grep versionName app/build.gradle | sed "s/.*'\(.*\)'.*/\1/")
          TAG="v${VER}-${{ github.run_number }}"
          gh release create "$TAG" StrukturGeologiya.apk \
            --title "Struktur geologiya ${VER} (${{ github.run_number }})" \
            --notes "Telefonga o'rnatish uchun StrukturGeologiya.apk faylini yuklab oling." \
            --latest
```
