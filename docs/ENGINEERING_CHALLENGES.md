# Engineering Challenges

Outcomes describe intended behaviour of the design; no metrics are claimed.

---

## 1. Drawing over the system after unlock

**Problem**
A web view cannot react to the phone being unlocked.

**Engineering approach**
A Java foreground component listens for the unlock and draws the overlay, while settings come from the React app.

**Trade-offs**
It needs extra permissions and depends on each maker's background limits.

**Outcome**
The effect appears without the app being open.

---

## 2. Permission setup people can finish

**Problem**
Several special permissions in a row lose users.

**Engineering approach**
Setup is guided step by step and ends with a test unlock.

**Trade-offs**
A longer first run.

**Outcome**
Users see whether it works before they leave setup.

---

## 3. Consent before advertising

**Problem**
Ads and analytics have regional consent rules.

**Engineering approach**
Advertising and analytics are gated on the user's consent choice.

**Trade-offs**
Some sessions have no personalised ads.

**Outcome**
The choice is respected from the first launch.
