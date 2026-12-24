# 📚 NoteShere

**Share class notes, not excuses.** NoteShere is a lightweight web app where students upload pictures and PDFs of their notes by subject, and browse or download what classmates have shared.

## ✨ Features

- **Google sign-in** powered by Supabase Auth
- **Upload by subject**: several pictures or PDFs at once, up to 50 MB each
- **Custom subjects** with your own name, icon and colour (saved on your device)
- **Full-screen viewer** with swipe, pinch zoom, double tap and keyboard arrows
- **Downloads**: one file at a time or everything at once
- **Manage your own uploads**: replace or delete them
- **Animated glass interface** with light and dark themes, a lighter mode for low-end devices and reduced-motion support

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, vanilla JavaScript (single file) |
| Auth, database, storage | Supabase |
| Hosting | Vercel |

No build step and no framework.

## 📁 Project Structure

```
.
├── index.html    # The whole app
├── vercel.json   # Security headers
└── README.md
```

## 🚀 Getting Started

### 1. Clone

```bash
git clone https://github.com/mihirdn1874/NoteShere.git
cd NoteShere
```

### 2. Set up Supabase

1. Create a Supabase project.
2. Enable **Google** under Authentication → Providers.
3. Create a `notes` table with these columns:

   | Column | Purpose |
   |---|---|
   | `id` | Primary key, generated automatically |
   | `owner` | Uploader's user ID, default `auth.uid()` |
   | `sender` | Uploader's display name |
   | `subject` | Subject ID |
   | `path` | File location in storage |
   | `created_at` | Timestamp, default `now()` |

4. Create a **private** storage bucket named `notes`.
5. Turn on Row Level Security and add policies (see Security).
6. In `index.html`, replace the Supabase URL and publishable key with your own.
7. Add your site address under Authentication → URL Configuration.

### 3. Run locally

```bash
python -m http.server 3000
```

Open `http://localhost:3000` and add that address to the Supabase redirect URLs.

### 4. Deploy

Import the repository into Vercel. Every push to `main` then deploys automatically.

## 🔒 Security

- The publishable key is meant to be public. **Never commit the secret or service role key.**
- Data protection depends on Row Level Security. The intended rules are:
  - Signed-in users can read all notes.
  - Users can add, change and delete only their own rows.
  - Users can write only inside their own storage folder (`<user-id>/`).
- Signed-in users can see each uploader's name. Do not upload private documents.

## 🗺️ Roadmap

- [ ] Search and filter
- [ ] Sync custom subjects across devices
- [ ] Offline support

## 👤 Author

**Designed and created by Mihir**
[@mihirdn1874](https://github.com/mihirdn1874)
