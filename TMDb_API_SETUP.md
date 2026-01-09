# TMDb API Setup Guide

## Getting Your Free TMDb API Key

The app uses **The Movie Database (TMDb)** API to fetch movie and TV show information. Follow these steps to get your free API key:

### Step 1: Create a TMDb Account
1. Go to [https://www.themoviedb.org/signup](https://www.themoviedb.org/signup)
2. Fill in your details and create an account
3. Verify your email address

### Step 2: Request an API Key
1. Log in to your TMDb account
2. Go to [https://www.themoviedb.org/settings/api](https://www.themoviedb.org/settings/api)
3. Click on "Request an API Key"
4. Choose "Developer" (free option)
5. Accept the Terms of Use
6. Fill in the application form:
   - **Application Name**: IPTV Player
   - **Application URL**: Leave blank or use your project URL
   - **Application Summary**: Personal IPTV streaming application with movie/TV metadata

### Step 3: Get Your API Key
1. After submitting, you'll receive your **API Key (v3 auth)**
2. Copy this key

### Step 4: Add API Key to the App
1. Open the project in Xcode
2. Navigate to: `IPTV/Services/TMDbService.swift`
3. Find this line:
   ```swift
   private let apiKey = "YOUR_API_KEY"
   ```
4. Replace `"YOUR_API_KEY"` with your actual API key:
   ```swift
   private let apiKey = "1234567890abcdef1234567890abcdef"
   ```

### Step 5: Done!
That's it! The app will now automatically fetch:
- Movie & TV show posters
- High-quality backdrop images
- Plot summaries
- Cast & crew information
- Ratings, release dates, and more

## API Limits (Free Tier)
- **1,000 requests per day**
- No credit card required
- Perfect for personal use

## Optional: API Read Access Token (v4)
For higher limits, you can also use the v4 API Read Access Token:
1. In the same API settings page, copy the **API Read Access Token**
2. In `TMDbService.swift`, update:
   ```swift
   private let accessToken = "YOUR_ACCESS_TOKEN"
   ```

## Troubleshooting
- **Error: Invalid API Key**
  - Make sure you copied the entire key without spaces
  - Verify your TMDb account is verified
  
- **Error: Request Limit Exceeded**
  - Free tier has 1000 requests/day
  - Wait 24 hours or upgrade to a paid plan

- **No Images Loading**
  - Check your internet connection
  - Verify the API key is correct
  - Check Xcode console for error messages

## TMDb Attribution
This product uses the TMDb API but is not endorsed or certified by TMDb.

<img src="https://www.themoviedb.org/assets/2/v4/logos/v2/blue_long_1-8ba2ac31f354005783fab473602c34c3f4fd207150182061e425d366e4f34596.svg" alt="TMDb" width="200"/>

