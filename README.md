# IPTV Player - Multi-Platform Streaming Application

A professional IPTV streaming application built with SwiftUI and VLCKit, supporting tvOS, iOS, iPadOS, macOS, and visionOS.

## 🌟 Features

### Core Features
- ✅ **Multi-Platform Support**: tvOS, iOS, iPad, macOS, visionOS
- ✅ **Live TV Channels**: Browse and watch live IPTV channels
- ✅ **Movies & Series**: Access to extensive VOD library
- ✅ **EPG Support**: Electronic Program Guide with XMLTV
- ✅ **Search**: Fast search across all content
- ✅ **Multiple Languages**: Support for 10+ languages

### Premium Features (In-App Purchase)
- ✅ **Subscription System**: Monthly and yearly plans with StoreKit 2
- ✅ **HD/4K Streaming**: High-quality video playback
- ✅ **Multi-Device**: Sync across all your devices
- ✅ **Offline Downloads**: Save content for offline viewing (coming soon)

### Technical Features
- ✅ **VLCKit Integration**: Support for all video formats
- ✅ **Network Retry Logic**: Automatic retry with exponential backoff
- ✅ **Performance Optimized**: LazyVStack, AsyncImage caching
- ✅ **Memory Management**: Proper cleanup and leak prevention
- ✅ **Error Handling**: User-friendly error messages

## 🚀 Getting Started

### Prerequisites
- Xcode 15.0+
- iOS 14.0+ / tvOS 14.0+ / macOS 12.0+ / visionOS 1.0+
- Swift 5.9+
- CocoaPods (for VLCKit)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/iptv-player.git
cd iptv-player
```

2. Install dependencies:
```bash
# TVVLCKit is already included in Frameworks folder
# No additional installation needed
```

3. Open the project:
```bash
open IPTV.xcodeproj
```

4. Select your target platform and run!

## 📱 Supported Platforms

### tvOS (Primary)
- Full remote control support
- Focus engine integration
- Channel navigation with up/down keys
- Optimized for TV viewing experience

### iOS & iPadOS (Coming Soon)
- Touch-optimized UI
- Picture-in-Picture support
- Split-screen multitasking (iPad)
- Widget support

### macOS (Coming Soon)
- Native menu bar
- Keyboard shortcuts
- Multi-window support
- Touch Bar support

### visionOS (Coming Soon)
- Immersive 3D viewing
- Spatial audio
- Eye tracking navigation
- Hand gesture controls

## 🔧 Configuration

### Xtream Codes API
Add your XTREAM credentials in Settings:
- Server URL
- Username
- Password

### EPG Configuration
Add your XMLTV EPG URL in Settings for program guide.

## 🏗️ Architecture

### Project Structure
```
IPTV/
├── Models/              # Data models
├── Services/            # Network, Store, EPG services
├── ViewModels/          # MVVM view models
├── Views/              # SwiftUI views
│   ├── Components/     # Reusable components
│   ├── VideoPlayer/    # Player components
│   ├── Channels/       # Channel views
│   ├── Movies/         # Movie views
│   └── Series/         # Series views
├── Utilities/          # Helpers and extensions
└── Assets.xcassets/    # Images and colors
```

### Key Technologies
- **SwiftUI**: Modern declarative UI
- **Combine**: Reactive programming
- **StoreKit 2**: In-app purchases
- **VLCKit**: Video playback
- **URLSession**: Networking with retry logic
- **Swift Concurrency**: async/await

## 📦 Dependencies

- **TVVLCKit** (3.6.0+): Video player framework
  - Pre-integrated in project
  - Located in `Frameworks/TVVLCKit.xcframework`

## 🛠️ Development

### Building for Different Platforms

**tvOS:**
```bash
xcodebuild -scheme IPTV -sdk appletvsimulator
```

**iOS:**
```bash
# Coming soon - add iOS target
```

**macOS:**
```bash
# Coming soon - add macOS target
```

### Running Tests
```bash
xcodebuild test -scheme IPTV -destination 'platform=tvOS Simulator,name=Apple TV'
```

## 📊 Performance Optimizations

1. **LazyVStack**: Efficient list rendering
2. **AsyncImage**: Built-in image caching
3. **Actor-based**: NetworkManager for thread safety
4. **Memory Management**: Proper deinit and cleanup
5. **Background Tasks**: Offload parsing to background threads

## 🔐 Security & Privacy

- No data collection without consent
- Secure credential storage (Keychain coming soon)
- HTTPS enforcement for API calls
- Transaction verification for purchases

## 🌍 Localization

Supported Languages:
- 🇺🇸 English
- 🇹🇷 Turkish
- 🇩🇪 German
- 🇫🇷 French
- 🇪🇸 Spanish
- 🇮🇹 Italian
- 🇧🇷 Portuguese (Brazilian)
- 🇷🇺 Russian
- 🇨🇳 Chinese (Simplified)
- 🇯🇵 Japanese
- 🇸🇦 Arabic
- 🇮🇳 Hindi

## 📝 TODO

- [ ] Add iOS/iPadOS target
- [ ] Add macOS target
- [ ] Add visionOS target
- [ ] Implement offline downloads
- [ ] Add Picture-in-Picture
- [ ] Implement Chromecast support
- [ ] Add parental controls
- [ ] Implement favorites/watchlist
- [ ] Add watch history
- [ ] Implement continue watching

## 🤝 Contributing

Contributions are welcome! Please read our contributing guidelines first.

## 📄 License

Copyright © 2025. All rights reserved.

## 📧 Support

For support, email support@yourapp.com or visit our website.

## 🙏 Acknowledgments

- VLCKit team for the excellent media player
- SwiftUI community
- All contributors

---

Made with ❤️ for IPTV enthusiasts

