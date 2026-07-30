# NativePHP Mobile Plugins

A collection of free, self-contained plugins for [NativePHP Mobile](https://nativephp.com) apps. Each one is a drop-in replacement for its paid NativePHP counterpart (or, for Browser, a standalone plugin with no paid equivalent) — no paid plugin dependency, just Composer.

## Packages

| Package                          | What it does                                                      |
| -------------------------------- | ----------------------------------------------------------------- |
| [Biometric](./Biometric)         | Face ID / Touch ID / Android biometric prompt authentication      |
| [Scanner](./Scanner)             | QR code & barcode scanning via the device camera or photo gallery |
| [Browser](./Browser)             | In-app browsing (WebView) plus native OAuth sign-in               |
| [FileAccess](./FileAccess)       | Native "save file" / "open file" pickers for arbitrary documents  |
| [SecureStorage](./SecureStorage) | Hardware-backed encrypted key-value storage (Keystore / Keychain) |

Every package ships the same three pieces: a Laravel facade, JS/TypeScript bindings, and a native Kotlin (Android) / Swift (iOS) implementation — so it works the same whether you're calling it from Blade, Livewire, or JS (Vue/React/Inertia).

Click into any package above for its full README — installation, API reference, events, and platform notes.

## Example App

[Authenticator](https://github.com/SandipGhimire/Authenticator) is a full example app built with all 5 packages in this repo: Biometric, Scanner, Browser, FileAccess, and SecureStorage.

## Requirements

- PHP ^8.2
- [`nativephp/mobile`](https://nativephp.com) ^3.0
- `livewire/livewire` — only needed if you use the `#[OnNative]` attribute

## Installation

Install only the package(s) you need:

```bash
composer require sghimire/mobile-biometric
composer require sghimire/mobile-scanner
composer require sghimire/mobile-browser
composer require sghimire/mobile-file-access
composer require sghimire/mobile-secure-storage
```

Then register whichever you installed with NativePHP and rebuild the native shell:

```bash
php artisan native:plugin:register
php artisan native:install
```

## License

MIT — see [LICENSE](./LICENSE).
