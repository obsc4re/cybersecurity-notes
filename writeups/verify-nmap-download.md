# Verifying the integrity of a software download

## Goal

Before installing a security tool, check that the file I downloaded is exactly the one the developer published. This protects against corrupted files and against tampered or fake installers.

## What I did

I wanted to install Nmap (with its GUI, Zenmap) on macOS.

1. **Used the official site only.** I downloaded `nmap-7.993.dmg` from the macOS section of nmap.org, over HTTPS. Fake sites that imitate popular tools are a common way to spread malware.
2. **Calculated the file hash** in Terminal:

   ```
   shasum ~/Downloads/nmap-7.993.dmg
   ```

   A hash is a unique "fingerprint" of a file: if even one byte changes, the result is completely different.
3. **Found the published hash.** The Nmap project publishes a digest file for each release at `nmap.org/dist/sigs/` (`nmap-7.993.dmg.digest.txt`).
4. **Compared the two values.** The site writes the hash in uppercase and in groups of characters. After removing the spaces and ignoring the case, my SHA-1 matched the published one:

   ```
   e263282cd0ef9880eacb478e147f41cd4e36e11b
   ```

5. **Installed it only after the check.** When Zenmap asked for the administrator password, I entered it only because I had opened the program myself and had already verified the file.

## What I learned

- A matching hash shows that my copy is identical to the published one. It is a quick integrity check.
- SHA-1 is an old algorithm. For a stronger check I can compare the SHA-256 value (`shasum -a 256 <file>`), which the same digest file also lists.
- A hash published on the same site only proves the file was not corrupted or swapped on the way. The strongest check is the **PGP signature** (`.asc` file), which needs GPG to verify.
- Administrator rights are powerful: give them only to software I trust and only when I know why they are requested.

## Related concepts

Software integrity, hashing, supply-chain risk, principle of least privilege.
