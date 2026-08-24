# PC Management

Note e setup locali per il PC.

## Dual GitHub SSH (`yamasimo` + `marcatos`)

Due account GitHub sullo stesso PC, separati per **cartella progetto**, host SSH e `git includeIf`.

| Uso | Cartella | Account | Host SSH | Visibilità | Identità commit |
| --- | --- | --- | --- | --- | --- |
| Lavoro | `C:\Users\simone.marcato.IAFSTORE\GitHub` | `yamasimo` | `github.com` | sempre **private** | `yamasimo` / `simone.marcato@yamamotonutrition.com` |
| Personale | `C:\Users\simone.marcato.IAFSTORE\OneDrive - Yamamoto SpA\Documenti\Personale` | `marcatos` | `github.com-personal` | sempre **public** | `marcatos` / `marcato.simone@gmail.com` |

### Automazioni già configurate

- SSH: `~/.ssh/config` con host `github.com` e `github.com-personal`
- Git identity: `~/.gitconfig` → `includeIf` su `~/.gitconfig-work` / `~/.gitconfig-personal`
- Cursor rule globale: `~/.cursor/rules/dual-github-by-folder.mdc` (`alwaysApply: true`)

Nei repo personali, HTTPS/`git@github.com:` vengono riscritti a `git@github.com-personal:` via `~/.gitconfig-personal`.

### Clone (personale)

```bash
git clone git@github.com-personal:marcatos/<repo>.git
```

### Remote esistente (personale)

```bash
git remote set-url origin git@github.com-personal:marcatos/<repo>.git
```

### Clone / remote (lavoro)

Usa `git@github.com:...` (account `yamasimo`), sotto la cartella `GitHub`.

### Verifica autenticazione

```bash
ssh -T git@github.com
# Hi yamasimo!

ssh -T git@github.com-personal
# Hi marcatos!
```

### Note

- Non committare chiavi private in questo repository.
- L’account attivo di `gh` resta tipicamente `yamasimo` per il lavoro; per operazioni `gh` personali: `gh auth switch --user marcatos`.
- Nuovi repo di lavoro → org `iafnetworkspa`, **private**; nuovi repo personali → account `marcatos`, **public**.

## Periferiche

Mouse in uso: **Logitech M170** (HID standard). Non serve software Logitech.

Il 24/08/2026 sono stati disinstallati residui della postazione di casa (nessuna webcam Logitech su questo PC):

- Logi Options+
- Logitech G HUB
- Logitech Capture
- Logi Plugin Service

Sul PC restano due ricevitori 2.4 GHz attivi insieme (Logitech M170 + kit **LIDL Deskset**) e il touchpad. Due dongle vicini possono far saltare lo scroll: se ricapita, staccare il dongle LIDL quando si usa solo l’M170.

## Reattività (24/08/2026)

Dell Latitude 5550, 16 GB RAM. Il collo di bottiglia è la **RAM** (spesso <1 GB libera con Cursor, ChatGPT, Chrome e Termius aperti), non il disco (C: ~136 GB liberi).

Applicato:

- Trasparenza e animazioni finestre disattivate
- Xbox Game Bar / Game DVR disattivati (possono aggiungere lag all’input)
- Sospensione selettiva USB disattivata (CA e batteria)
- Avvio rapido disattivato (`HiberbootEnabled=0`)
- MuseAuthService e MapsBroker impostati su Manuale
- Residuo registro “Logitech Download Assistant” rimosso

Non toccato (lavoro o uso voluto): OneDrive, Malwarebytes, Teams, AnyDesk, ClickUp, WinXCorners. BlueStacks e ClickUp sono già disabilitati all’avvio. I widget sulla taskbar sono bloccati da policy aziendali.
