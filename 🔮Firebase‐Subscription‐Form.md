```md
# Firebase Subscription Form

## Firebase Configuration and Initialization

```js
const firebaseConfig = {
  apiKey: "AIzaSyDW2BWFp5EvQmfMPUvgNYaqmYde0S49uOI",
  authDomain: "form-archdot.firebaseapp.com",
  projectId: "form-archdot",
  storageBucket: "form-archdot.appspot.com",
  messagingSenderId: "614347302945",
  appId: "1:614347302945:web:f3491281632234c7265b60"
};

firebase.initializeApp(firebaseConfig);
const db = firebase.firestore();
```

## 🪄 Subscription Function

▫️Validates email input and stores it in Firestore.

```
function subscribe() {
  const emailInput = document.getElementById('subscriber-email');
  const email = emailInput.value.trim();

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!emailRegex.test(email)) {
    alert('Please enter a valid email address.');
    return;
  }

  db.collection('subscribers').add({
    email: email,
    createdAt: firebase.firestore.FieldValue.serverTimestamp()
  })
  .then((docRef) => {
    alert('Thank you for subscribing!');
    emailInput.value = '';
  })
  .catch((error) => {
    alert('Error saving email: ' + error.message);
  });
}
```
## 📖 Notes

   ▫️ Make sure Firestore is enabled in your Firebase project.

   ▫️   Replace the config with your project details.