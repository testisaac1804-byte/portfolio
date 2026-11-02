# Five typo domains, one payload slot — field report

**Goal.** Someone handed over five brand-typo hostnames in one sitting (`instagarm`, `amaz0n`, `youtub3`,
`faceboook`, `disc0rd.xyz`) as if they were one phenomenon. Answer, per host and with evidence: what is actually
served, does it harvest anything, and where is the line between "a kid's practice page" and "a working lure".

## Constraints

- Nothing gets executed. A Windows PE arrives inside the set; hold it at mode 0444 outside any build path and parse it
  as bytes. No sandbox run, no emulation, no unpacking.
- No third-party scanning service. The verdict has to come from the file's own structure, so it can be explained.
- Read-only probing: plain `curl` with a desktop UA, raw `dig`, `whois`, `ffprobe`. No headless browser needed for
  static pages, and no attempt to interact with anything that looks like a login.
- Report is light-theme, self-contained HTML (no external CSS/JS/fonts) so it renders identically on the deployed
  site and in print.
- Publishing rule: the sample itself is NOT published. A page that mirrors a lure is a page with a live download
  link; the hashes and the import table are the artifact.

## Method

1. **Probe before theorising.** For each host: status, headers, redirect chain (unfollowed and followed), body size,
   DNS A/NS, WHOIS creation/expiry/registrar, and a `www.` certificate check. `www.<name>.vercel.app` never has a
   certificate — that alone kills half the "it's a clone of a clone" stories.
2. **Fingerprint the page, don't read the vibe.** Count `<script>` tags and which ones are external, count password
   inputs, dump `<form>` tags and their `action` attributes, count `fetch`/`XMLHttpRequest`/`eval`, and list every
   external host referenced. A credential phish has to send the credential somewhere; these four numbers settle it.
3. **Pull the payload, then measure it.** Size, SHA-256, `ffprobe` for media. For the PE: machine, subsystem, section
   table (names included), build timestamp, import table with per-DLL counts, COFF symbol count, and the overlay
   (`file size − last section end`).
4. **Resolve `/nn` section names.** Sections named `/4`, `/19`, `/31` … are COFF long-name references into the string
   table — they are the DWARF `.debug_*` sections, which is why a hello-world compiles to 1.9 MB.
5. **Prove the boring answer.** A 924,941-byte overlay is the first thing to flag; the check that clears it is content
   (`\.file` records, 21,717 symbols, a 534,035-byte string table of mangled `libstdc++` names, entropy 4.93, zero
   URLs) — not a vibe about size.
6. **Use controls for negative claims.** "This alias is dead" is worthless alone: probe two names that were never
   registered and show the 404 body is identical, 107 bytes, from the same wildcard range.
7. **Probe the neighbourhood, then refuse the conspiracy.** Eleven sibling typo names were checked; ten are unrelated
   projects (Vue demo, film site, two Next.js starters). Report that explicitly — the tempting error here is to
   pattern-match a campaign out of shared typing mistakes.
8. **Collect the taxonomy as it appears.** While probing neighbours, 451 (legal block) and 402 (payment) turned up
   live, which is what turns "some of these are down" into an actual explanation.

## Traps

- **A 404 on `*.vercel.app` proves almost nothing.** Deleted project, removed-after-abuse, and never-claimed are the
  same 107 bytes. Say "nothing is served", never "it was taken down", unless a 451 says otherwise.
- **451 is the interesting one.** `blocked for legal reasons` means the deployment still exists and a rights-holder
  complained — the only status in the set that is positive evidence of impersonation.
- **An empty `action=""` plus inputs outside the `<form>`** is the signature of a hand-coded practice page, not a kit.
  Check DOM position, not just the presence of a password field.
- **Low import count is the strongest static signal** for a non-dropper: no `ws2_32`, `wininet`, `winhttp`, `urlmon`,
  `crypt32`, `advapi32` means no socket, no download, no registry persistence, whatever the file is called.
- **Internet Archive was offline** for the whole session (`Temporarily Offline`), so no historical capture existed for
  the dead alias. Record the gap instead of implying the page has no history.
- **Analysis pages get the site skin injected.** Register nothing in `SKIP_PREFIX` for this one: the byte-identical
  artifact is `evidence.json` (JSON is never themed), so its printed SHA-256 still matches after deploy — verify with
  `curl -s <live>/evidence.json | shasum -a 256`.

## Deliverable

`analysis/typo-squat-dossier/` — `report.html` (masthead → verdict → the five → per-host evidence → the executable →
death taxonomy → method/limits → raw evidence), `evidence.json` (every probe, regenerable by script), `assets/`
(three screenshots), plus `prompts/typo-squat-dossier-prompt.md` and one card in the `des:` array.
