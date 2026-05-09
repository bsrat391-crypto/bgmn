# FLY - Study & Notes Sharing App 📚

A beautiful, dark-mode study app where you and your friends can share notes, PDFs, images, and chat in real-time.

## Features ✨

- 📝 Upload and organize study notes
- 📄 Share PDFs and documents
- 🖼️ Upload images and screenshots
- 💬 Real-time chat with friends
- 🌙 Beautiful dark mode UI
- 🔐 Secure authentication with Firebase
- 👥 User access control (Admin & Guest roles)
- 📚 Organize by subjects/classes
- 🔍 Search and filter notes
- 📱 Mobile-friendly design

## Project Structure

```
bgmn/
├── frontend/                 # React app
│   ├── src/
│   │   ├── components/      # React components
│   │   ├── pages/           # Pages (Login, Dashboard, Chat)
│   │   ├── styles/          # CSS (dark mode)
│   │   ├── firebase/        # Firebase config
│   │   └── App.js
│   ├── package.json
│   └── public/
│
├── firebase-config.js        # Firebase setup
├── README.md                 # This file
└── .gitignore
```

## Tech Stack 🚀

- **Frontend:** React.js
- **Backend:** Firebase (Firestore)
- **Authentication:** Firebase Auth
- **File Storage:** Firebase Storage
- **Real-time:** Firebase Realtime Database
- **Styling:** CSS3 (Dark Mode)

## Setup Instructions

### Prerequisites
- Node.js installed
- npm or yarn
- Firebase account (free tier available)

### Step 1: Clone the Repository
```bash
git clone https://github.com/bsrat391-crypto/bgmn.git
cd bgmn/frontend
```

### Step 2: Install Dependencies
```bash
npm install
```

### Step 3: Setup Firebase
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project called "FLY"
3. Enable:
   - Authentication (Email/Password)
   - Cloud Firestore
   - Cloud Storage
4. Copy your Firebase config
5. Create `.env` file in `frontend/` folder:

```
REACT_APP_FIREBASE_API_KEY=your_api_key
REACT_APP_FIREBASE_AUTH_DOMAIN=your_auth_domain
REACT_APP_FIREBASE_PROJECT_ID=your_project_id
REACT_APP_FIREBASE_STORAGE_BUCKET=your_storage_bucket
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
REACT_APP_FIREBASE_APP_ID=your_app_id
```

### Step 4: Run the App
```bash
npm start
```

The app will open at `http://localhost:3000`

## How It Works 🎯

### 1. **Sign Up / Login**
- Create account with email and password
- Firebase handles secure authentication

### 2. **Dashboard**
- View all your uploaded notes
- See shared notes from friends
- Organized by subject/class

### 3. **Upload Files**
- Click "Upload" button
- Select PDF, image, or document
- Add title and subject
- File stored in Firebase Storage

### 4. **Chat**
- Real-time messaging with friends
- Discuss notes and materials
- See who's online

### 5. **Access Control**
- **You (Admin):** Full access - create, edit, delete everything
- **Friends (Guest):** Limited access - view, comment, download only

## User Roles 👥

### Admin (You)
- ✅ Create and delete subjects
- ✅ Upload/delete files
- ✅ Delete messages
- ✅ Manage user access
- ✅ View analytics

### Guest (Friends)
- ✅ View all notes
- ✅ Download files
- ✅ Chat and comment
- ❌ Cannot delete (only admin)
- ❌ Cannot manage subjects

## Features Coming Soon 🔮

- [ ] Like/react to notes
- [ ] Advanced search filters
- [ ] Note collections/playlists
- [ ] Grade tracking
- [ ] Study reminders
- [ ] PDF annotations
- [ ] Offline mode
- [ ] Dark mode toggle (currently forced dark)

## Deployment 🚀

### Deploy to Firebase Hosting

```bash
npm run build
firebase login
firebase deploy
```

Your app will be live at: `https://your-project.firebaseapp.com`

## Troubleshooting 🔧

**Issue:** Files not uploading
- Check Firebase Storage rules
- Verify user is authenticated

**Issue:** Chat not working
- Check Firestore is enabled
- Verify Realtime Database rules

**Issue:** Login failing
- Check Firebase Authentication is enabled
- Verify email/password provider is active

## Support & Questions

For issues or questions:
1. Check Firebase documentation
2. Review console errors (F12 in browser)
3. Ask in the chat with your friends!

## License

Private - For you and your friends only

---

**Made with ❤️ by bsrat391-crypto**

Happy studying! 📚✨
