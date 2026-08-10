# PC Management

Note e setup locali per il PC.

## Dual GitHub SSH (`yamasimo` + `marcatos`)

Due account GitHub sullo stesso PC, separati via host alias SSH.

| Uso | Account | Host SSH | Chiave | Identità commit |
| --- | --- | --- | --- | --- |
| Lavoro | `yamasimo` | `github.com` | `~/.ssh/id_rsa` | globale: `yamasimo` / `simone.marcato@yamamotonutrition.com` |
| Personale | `marcatos` | `github.com-personal` | `~/.ssh/id_ed25519_marcatos` | locale al repo: `marcatos` / `marcato.simone@gmail.com` |

### Clone (personale)

```bash
git clone git@github.com-personal:marcatos/<repo>.git
cd <repo>
git config user.name "marcatos"
git config user.email "marcato.simone@gmail.com"
```

### Remote esistente (personale)

```bash
git remote set-url origin git@github.com-personal:marcatos/<repo>.git
git config user.name "marcatos"
git config user.email "marcato.simone@gmail.com"
```

### Clone / remote (lavoro)

Invariato: usa `git@github.com:...` (account `yamasimo`).

### Verifica autenticazione

```bash
ssh -T git@github.com
# Hi yamasimo!

ssh -T git@github.com-personal
# Hi marcatos!
```

### Note

- Non committare chiavi private in questo repository.
- L’account attivo di `gh` resta tipicamente `yamasimo` per il lavoro.
- I remote HTTPS verso `github.com` restano riscritti sul host di lavoro (`git@github.com:`).
