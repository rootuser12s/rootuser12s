# Learning Log

A daily record of real work — cybersecurity study, Python practice,
and building SILENT. One honest entry a day, no filler.

## 2026-12-25

- Rebuilt my GitHub profile with animated SVG artwork: binary rain,
  rotating rings and a side-by-side portrait of me and SILENT,
  the AI voice assistant I am building.
- Learned how SVG animation (SMIL) works inside a GitHub README —
  GitHub strips JavaScript, so all motion has to live in the SVG itself.
- Next: keep the daily streak with small real updates — study notes,
  SILENT improvements, and profile refinements.

## 2026-12-26

- Set up two-factor authentication on my GitHub account: passkeys as
  the preferred method, plus SMS and GitHub Mobile as backups.
- Learned why recovery codes matter — they are the last way back in
  if the phone is lost, so they need to be stored safely offline.
- Security lesson at my level: a strong password alone is not
  enough; a second factor stops most account takeovers.

## 2026-12-27

- Checked whether a new local AI model could run on my PC
  (i5, 16 GB RAM, no GPU) for SILENT.
- Learned that model size alone is not enough — local models
  mainly need GPU memory (VRAM), and a model needing a
  24-32 GB gaming GPU will not run well on my setup.
- Lesson: always check hardware requirements before trusting
  a "free local AI" claim; for now, a cloud API fits SILENT better.

## 2026-12-28

- Hit a phone-verification prompt while signing in to a tool I use
  for content work, and had to confirm the sign-in on my own phone.
- Learned to check every approval prompt before tapping yes: it
  should be a sign-in I started myself, on a device and location
  I recognise.
- Security lesson at my level: attackers send fake prompts hoping
  you approve without reading — an unknown prompt means deny it
  and change the password, not tap through.

## 2026-12-29

- Checked a claim that wrapping a coding tool's CLI as a local
  OpenAI-compatible API makes it "unlimited" for SILENT.
- Learned the wrapper changes the interface, not the limits: the
  account quota and rate limits still apply, and routing around
  them can risk the main account itself.
- Lesson at my level: for a project I depend on, a legitimate
  free API key with known limits beats an "unlimited" shortcut
  that could get the account banned.

## 2026-12-30

- Reviewed the third-party apps connected to my Google account
  after security emails showed several tools had been granted
  access to my profile, Drive and Gmail data.
- Learned that "Sign in with Google" can quietly give an app
  ongoing access, not just a one-time login — each connected
  app should be checked and removed if I no longer use it.
- Security lesson at my level: least privilege applies to my
  own accounts too; an app should only get the access it
  actually needs, for only as long as I use it.

## 2026-12-31

- Studied the difference between hashing and encryption, two
  ideas that are easy to mix up at my level.
- Encryption is reversible with the right key, so it protects
  data I need to read again; hashing is one-way, so a password
  hash can be checked without ever storing the real password.
- Security lesson: if a site can email me my old password, it
  was not storing it hashed — that is a warning sign.

## 2027-01-01

- Kept hitting expired sign-in sessions today while trying to
  use a tool I was already signed in to, and had to sign in again.
- Learned that staying signed in depends on a session token or
  cookie with an expiry time — when it expires or is revoked,
  the site asks for a fresh login even on the same device.
- Security lesson at my level: short sessions limit how long a
  stolen session stays useful, and session cookies should never
  be shared, because whoever holds one can act as that login.
