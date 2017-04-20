# Authen ด้วย email
เข้าไปเปิด enable ใน firebase ก่อน
```javascript
var auth = firebase.auth()
auth.signInWithEmailAndPassword("gas@gas.gas", "123456789").catch(function(error) {
  console.log(error.message)
})
```
# Authen ด้วย Facebook
```javascript
var provider = new firebase.auth.FacebookAuthProvider();
provider.addScope('user_birthday');
firebase.auth().signInWithPopup(provider).then(function(result) {
  console.log(result.credential.accessToken)
}).catch(function(error) {
  console.log(error.message)
})
```

# เรียก currentUser
```javascript
var auth = firebase.auth()
auth.currentUser
```

# Insert ลง DB
ต้อง Authen ก่อนเท่านั้น
```javascript
var database = firebase.database()
var messageDBref = database.ref("messages")
if (auth.currentUser) {
  messageDBref.push({text: something})
} else {
  console.log("User is required")
}
```

# Query จาก DB
```javascript
var database = firebase.database()
var messageDBref = database.ref("messages")
var pKey
messageDBref.orderByChild('name').equalTo('haha').on('child_added', function(snapshot) {
  console.log(snapshot.val())
  console.log('generated_id = ', snapshot.key)
  pKey = snapshot.key
});
```
### ถ้าจะ query จาก pkey ใช้ once แทน แล้วเติม ref
```javascript
var messageDBref = database.ref("messages/"+pKey)
messageDBref.once('value', function(snapshot) {
  console.log(snapshot.val())
  console.log('generated_id = ', snapshot.key)
});
```



# Storage upload file
ต้อง Authen ก่อนเช่นกัน

สมมุติ html มี `<input type="file" id="file" name="file"/>`
```javascript
function handleFileSelect(event) {
  var file = event.target.files[0];
  if (auth.currentUser) {
    var storageRef = firebase.storage().ref();
    storageRef.child('images/' + file.name).put(file, metadata).then(function(snapshot) {
      console.log('File available at', url);
    }).catch(function(error) {
      console.error('Upload failed:', error);
    });
  } else {
    console.log("User is required")
  }
}
document.getElementById('file').addEventListener('change', handleFileSelect, false);
```

# Function

```javascript
const functions = require('firebase-functions');

const admin = require('firebase-admin');
admin.initializeApp(functions.config().firebase);

exports.addMessage = functions.https.onRequest((req, res) => {
  const original = req.query.text;
  admin.database().ref('/messages').push({original: original}).then(snapshot => {
    res.redirect(200, "http://www.google.co.th");
  });
});

exports.makeUppercase = functions.database.ref('/messages/{pushId}/original')
    .onWrite(event => {
      const original = event.data.val();
      console.log('Uppercasing', event.params.pushId, original);
      const uppercase = original.toUpperCase();
      return event.data.ref.parent.child('uppercase').set(uppercase);
    });
```

# Cloud messaging
### Request permission
```javascript
firebase.messaging().requestPermission()
```

### เอา Token ก่อน
```javascript
  firebase.messaging().getToken().then(function(currentToken) {
    if (currentToken) {
      console.log('Got FCM device token:', currentToken);
    } else {
      firebase.messaging().requestPermission()
    }
  })
```
### เพิ่ม File firebase-messaging-sw.js
```
importScripts('/__/firebase/3.8.0/firebase-app.js');
importScripts('/__/firebase/3.8.0/firebase-messaging.js');
importScripts('/__/firebase/init.js');

firebase.messaging();
```

### Try Send message
```bash
curl -H "Content-Type: application/json" \
     -H "Authorization: key=SERVER-KEY" \
     -d '{
           "notification": {
             "title": "New chat message!",
             "body": "There is a new message in FriendlyChat",
             "icon": "/images/profile_placeholder.png",
             "click_action": "http://localhost:5000"
           },
           "to": "USER_TOKEN"
         }' \
     https://fcm.googleapis.com/fcm/send
```


### Try JS
```javascript
var key = 'SERVER-KEY';
var to = 'USER-TOKEN';
var notification = {
  'title': 'Portugal vs. Denmark',
  'body': '5 to 1',
  'icon': 'firebase-logo.png',
  'click_action': 'http://localhost:8081'
};

fetch('https://fcm.googleapis.com/fcm/send', {
  'method': 'POST',
  'headers': {
    'Authorization': 'key=' + key,
    'Content-Type': 'application/json'
  },
  'body': JSON.stringify({
    'notification': notification,
    'to': to
  })
}).then(function(response) {
  console.log(response);
}).catch(function(error) {
  console.error(error);
})
```

# Routing
At firebase.json
```json
{
  "database": {
    "rules": "database.rules.json"
  },
  "hosting": {
    "public": "public",
    "rewrites": [
      {
        "source": "/home",
        "destination": "/index.html"
      },
      {
        "source": "/authen",
        "destination": "/authen.html"
      },
      {
        "source": "/database",
        "destination": "/database.html"
      },
      {
        "source": "/storage",
        "destination": "/storage.html"
      },
      {
        "source": "/notification",
        "destination": "/notification.html"
      }
    ]
  }
}
```