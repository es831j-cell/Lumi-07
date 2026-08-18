# Lumi v0.7 Private Mode

Cumulative Android prototype update built on v0.6.

## New in v0.7
- Adults-only Private Mode with explicit 18+ opt-in
- Biometric unlock with phone PIN/pattern/password fallback
- Private session remains in memory only and expires after 10 minutes of inactivity
- Android `FLAG_SECURE` blocks screenshots and recent-app previews while Private Mode is active
- Floating Lumi overlay is stopped and suppressed during Private Mode
- Private memories are AES-256-GCM encrypted with an Android Keystore key, separated from normal memories, and saved only after an explicit remember command
- Private Tone choices: Warm, Playful, Flirty, Intimate
- Voice/text exits: “exit private mode”, “private mode off”, or “normal mode”

Private Mode changes interaction style. It does not disable consent, safety, authentication, or privacy boundaries.

Build with the included GitHub Actions workflow or your Build APK utility. Install the resulting APK over the prior Lumi installation.
