# BlackTriad Android

The Android client for the BlackTriad wardrobe management system.

## Tech Stack

- Java
- Android SDK (min API 26)
- Retrofit2 + Gson
- OkHttp logging interceptor
- Glide (image loading)
- ViewBinding

## Features

- JWT authentication with refresh tokens
- Wardrobe management with category filters
- Outfit combo builder
- Wear log tracking
- Lookbook with photo upload from gallery
- Bin with tabbed restore and permanent delete
- Admin panel (ADMIN/MODERATOR only)
- Burger menu navigation

## Setup

1. Clone the repo
2. Open in Android Studio
3. Update `ApiClient.java` with your API URL:

```java
public static final String BASE_URL = "https://your-api-url/api/v1/";
```

4. Build and run on a device or emulator (API 26+)

## Requirements

- Android Studio Hedgehog or later
- JDK 11+
- Physical device or emulator running Android 8.0+

## License

Copyright © 2026 Reyny Mxrk. All rights reserved.