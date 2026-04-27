# 🎬 IMDB Film Uygulaması (Redux)

Bu proje, **Workintech eğitim programı kapsamında** geliştirilmiş olup  
**React** ve **Redux** kullanılarak oluşturulmuş bir film yönetim uygulamasıdır.

Kullanıcılar filmleri listeleyebilir, yeni film ekleyebilir, silebilir ve favori listelerini yönetebilir.

---

## 🚀 Özellikler

- 📃 Tüm filmleri listeleme
- ➕ Yeni film ekleme
- ❌ Film silme
- ⭐ Favorilere ekleme / çıkarma
- 👁️ Favori panelini gizleme / gösterme
- 🔄 Redux ile global state yönetimi

---

## 🛠️ Kullanılan Teknolojiler

- React
- Redux
- React Router
- Vite
- Tailwind CSS

---

## 📁 Proje Yapısı
src/
│
├── components/
│ ├── MovieList.jsx
│ ├── Movie.jsx
│ ├── MovieHeader.jsx
│ ├── FavoriteMovieList.jsx
│ └── AddMovieForm.jsx
│
├── store/
│ ├── actions/
│ │ ├── movieActions.js
│ │ └── favoritesActions.js
│ │
│ ├── reducers/
│ │ ├── movieReducer.js
│ │ ├── favoritesReducer.js
│ │ └── index.js
│ │
│ └── store.js
│
├── App.jsx
└── main.jsx

---

## 🧠 State Yönetimi

Redux ile aşağıdaki yapılar yönetilmektedir:

- Film listesi
- Favori filmler
- Favori panelinin görünürlük durumu

---

## ▶️ Kurulum ve Çalıştırma

```bash
npm install
npm run dev

📌 Notlar
Aynı film birden fazla kez favorilere eklenemez
Bir film silindiğinde, favorilerden de otomatik kaldırılır
useSelector ve useDispatch hook'ları kullanılmıştır

🎓 Eğitim

Bu proje, Workintech Frontend Geliştirme Eğitimi kapsamında yapılmıştır.