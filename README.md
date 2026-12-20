# Talkable: Sign Language Back-End

Back-end for **Talkable**, my graduation project at Sinai University (2025). It helps deaf and hearing people talk to each other: it recognizes American Sign Language (ASL) letters and digits from the camera, and turns text into sign videos and images.

## Features

- **Sign recognition:** MediaPipe extracts hand landmarks and a scikit-learn classifier predicts the ASL letter or digit (26 letters and 10 digits). Works on single images and on live video.
- **Real-time video:** frames stream over Socket.IO and predictions come back live.
- **Text to sign:** text (Arabic or English) is translated to English, then shown as a sign video for the whole word, or letter by letter.
- **Authentication:** registration and login with JWT, passwords hashed with bcrypt, and protected routes.
- **Password reset with OTP:** a one-time code is sent by SMS through Twilio and checked before the password changes.
- **Media uploads:** endpoints to add sign videos and images.

## Tech stack

Python · Flask · Flask-SocketIO · SQLite · PyJWT · bcrypt · Twilio · MediaPipe · OpenCV · scikit-learn · NumPy

## Main endpoints

| Method | Route | Purpose |
|---|---|---|
| POST | `/register` | Create an account, returns a JWT |
| POST | `/login` | Log in with phone number and password |
| POST | `/forgot_password` | Send an OTP by SMS |
| POST | `/verify_otp` | Check the OTP and set a new password |
| GET | `/protected` | Example route that needs a JWT |
| POST | `/detect_sign` | Predict the sign in an uploaded image |
| POST | `/get_sign_images` | Turn text into sign videos or images |
| GET | `/get_videos` | List sign videos |
| POST | `/add_video`, `/upload_video`, `/upload_sign_image` | Upload media |

Socket.IO events: `video_frame` (send a frame, get a prediction) and `toggle_model`.

A Postman collection is included: `sign_language_api.postman_collection.json`.

## Run it locally

```bash
pip install -r requirements.txt
python API.py
```

The server runs on `http://localhost:5000`. Set your own `SECRET_KEY` and Twilio credentials in `API.py` before using SMS. The SQLite database is created on first run; add sign videos and images through the upload endpoints.

## Train the model

```bash
python collect_imgs.py      # capture images for each sign
python create_dataset.py    # extract hand landmarks
python train_classifier.py  # train and save model.p
```
