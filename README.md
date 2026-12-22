# biometric-gate

**The app just came back from the background. Lock it.**

`biometric-gate` stores a Face ID or fingerprint preference, drops the unlocked session on resume, and keeps sensitive screens hidden until the user authenticates.

It sits on top of `expo-local-authentication`: the OS still shows the biometric prompt, and this package adds the product layer around it.

- persisted **enabled** preference
- in-memory **unlocked** session
- **resume** lock (`AppState` + optional grace period)
- **screen** gate (`BiometricGate`)

## See it in 30 seconds

```bash
git clone https://github.com/aminakhtar5595/biometric-gate.git
cd biometric-gate
npm install
npm run build
```

That compiles the library into `build/`. Then drop the provider into an Expo app and wrap a screen, as shown below.

On a real device, enable the lock, send the app to the background, and come back. The gate stays up until Face ID or fingerprint succeeds.

## What just locked

| Moment | What the gate did |
| --- | --- |
| Enable lock | Challenged once, persisted `enabled`, unlocked the session |
| Leave the app | After `gracePeriodMs`, cleared `unlocked` |
| Return to the app | Showed the lock UI until `unlock()` succeeded |
| Open a vault screen | Rendered `BiometricGate` children only after unlock |

The preference survives a kill. The unlocked session lives in memory for this launch.

## Add it to your app

```bash
npx expo install biometric-gate expo-local-authentication @react-native-async-storage/async-storage
```

Add the Local Authentication config plugin (Face ID usage string and Android permissions) in `app.json`:

```json
{
  "expo": {
    "plugins": [
      [
        "expo-local-authentication",
        {
          "faceIDPermission": "Allow $(PRODUCT_NAME) to use Face ID."
        }
      ]
    ]
  }
}
```

```tsx
import { BiometricGate, BiometricLockProvider, useBiometricLock } from 'biometric-gate';

export default function App() {
  return (
    <BiometricLockProvider gracePeriodMs={30_000} lockOnResume>
      <RootNavigator />
    </BiometricLockProvider>
  );
}

function Settings() {
  const { enabled, enable, disable } = useBiometricLock();
  return (
    <Button
      title={enabled ? 'Disable lock' : 'Enable lock'}
      onPress={() => void (enabled ? disable() : enable())}
    />
  );
}

function VaultScreen() {
  return (
    <BiometricGate>
      <SecretContent />
    </BiometricGate>
  );
}
```

`BiometricLockProvider` owns the session. `BiometricGate` reads that session and decides whether children render.

## Lock on resume

With `lockOnResume` (default `true`), leaving the app clears the session after `gracePeriodMs` (default `0`, which locks immediately).

```tsx
<BiometricLockProvider gracePeriodMs={30_000} lockOnResume>
  <BiometricGate>
    <RootNavigator />
  </BiometricGate>
</BiometricLockProvider>
```

Put `BiometricGate` at the root (or a stack) to show the lock UI until `unlock()` succeeds. Pass `fallback` for a custom lock screen.

## Gate a screen

Wrap any sensitive screen in `<BiometricGate>`. When lock is off, or the session is already unlocked, children render as usual.

```tsx
<BiometricGate
  fallback={(ctx) => (
    <Button title="Unlock vault" onPress={() => void ctx.unlock()} />
  )}
>
  <SecretContent />
</BiometricGate>
```

Set `active={false}` to leave a gate inert without removing it from the tree.

## What gets gated

| Export | Role |
| --- | --- |
| `BiometricLockProvider` | Session, preference, and resume listener |
| `useBiometricLock()` | `enable` / `disable` / `lock` / `unlock` / state |
| `BiometricGate` | Renders children only when unlocked (or lock off) |
| `getBiometricCapability()` | Hardware and enrollment check |

| Hook field | What it means |
| --- | --- |
| `enabled` | User turned the lock on. Persisted in AsyncStorage |
| `unlocked` | This session passed a challenge. Memory only |
| `busy` | An enable, disable, or unlock prompt is in flight |
| `capability` | Last hardware / enrollment snapshot |

Provider options live next to the lock:

```tsx
<BiometricLockProvider
  gracePeriodMs={0}
  lockOnResume
  promptMessage="Unlock with biometrics"
  cancelLabel="Cancel"
  disableDeviceFallback={false}
  storageKey="@biometric-gate/enabled"
  defaultEnabled={false}
/>
```

`getBiometricCapability()` reports `available` when the device has biometric hardware and the user has enrolled.

## Requirements

- Expo SDK 52+ recommended (uses `expo-local-authentication`)
- iOS: Face ID or Touch ID enrolled for a real-device test
- Android: fingerprint or biometric enrolled

`npm run build` writes TypeScript output to `build/`. `npm run lint` checks `src/`.

## Why it exists

`expo-local-authentication` can show Face ID. Product lock still needs a preference, a session, and a resume rule. `biometric-gate` gives you a small loop for that problem:

1. Persist whether the lock is on
2. Clear the unlocked session when the app goes to the background
3. Hide the screen until the next successful challenge

## Roadmap

- Example Expo app with resume and screen gates
- Tests for enable, resume lock, and storage
- Themed default lock screen

## License

MIT
