# **Engineering Rules** (AI Assisted Development)

### **File: `ENGINEERING_RULES.md` (living)**

## **1. Setting curl test parameters**

*(Edited 2026-02-22)*

```bash
export API_BASE="http://localhost:3000"
export AUTH_TOKEN="<<paste-jwt>>"
```

## **2. Using Tailscale for remote testing**

*(Edited 2026-02-22)*

**Windows (PowerShell)**
```powershell
$TS_IP = (tailscale ip -4 | Select-Object -First 1).Trim()
$env:REACT_NATIVE_PACKAGER_HOSTNAME=$TS_IP
npx expo start --clear
```

Reset to local:
```powershell
Remove-Item Env:REACT_NATIVE_PACKAGER_HOSTNAME -ErrorAction SilentlyContinue
npx expo start --clear
```

## **3. In-app Debug HUD (optional, dev-only)**

*(Edited 2026-02-22)*

Purpose: show a live “where am I?” overlay in the Expo app during development (screen/stack path + optional params).

### **3.1 Runbook: start Expo with Debug HUD enabled**

*(Added 2026-02-22)*

macOS/Linux:
```bash
EXPO_PUBLIC_DEBUG_HUD=1 npx expo start --clear
```

Windows PowerShell:
```powershell
$env:EXPO_PUBLIC_DEBUG_HUD="1"; npx expo start --clear
```

Disable:
```bash
EXPO_PUBLIC_DEBUG_HUD=0 npx expo start --clear
```

## **4. Feed list de-duplication & key stability**

*(Added 2026-02-22)*

When building any list UI backed by polling/refresh (e.g., Home Feed):

* Always de-duplicate items by their canonical id (e.g., `feed_item_id`) after merges.
* For first-page refreshes (offset=0), ensure the update is **replace + dedupe**, not append.
* Ensure list keys are stable and explicit:
  * `keyExtractor={(item) => 'feed-' + item.feed_item_id}`
* Add a unit test proving “double-apply of the same payload does not create duplicates”.

## **5. Home Feed — No photo, no feed (verification)**

*(Added 2026-02-22)*

**DB smoke test**
```sql
CALL sp_feed_list_for_user(33, 50, 0, NULL, NULL);
-- Expect: zero rows with media_id IS NULL or media_url IS NULL
```

**Backend regression test**
```bash
npx jest tests/routes/feed.test.ts --no-coverage
```

**Mobile regression test**
```bash
cd onsjag-mobile && npx jest src/__tests__/hooks/useFeed.test.ts --no-coverage
```
