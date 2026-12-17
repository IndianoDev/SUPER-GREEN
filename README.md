# meu-green-squares

Automação de atividade no GitHub: preenchimento retroativo (`scripts/backfill.py`) e commit diário via GitHub Actions (`.github/workflows/daily-pulse.yml`).

## Pré-requisitos
- Repositório **não-fork**, branch padrão `main`.
- `user.email` = e-mail verificado da conta GitHub (ou noreply).
- Se o repo for privado, ative *Private contributions* no perfil.

## Uso
```bash
git init -b main
git config user.name "SEU_NOME"
git config user.email "SEU_EMAIL_VERIFICADO"
git add .gitignore README.md scripts/backfill.py .github/workflows/daily-pulse.yml
git commit -m "chore: initial setup"
python scripts/backfill.py --days 365 --empty-prob 0.25 --min-commits 1 --max-commits 8
git remote add origin https://github.com/SEU_USUARIO/SEU_REPO.git
git push -u origin main
```

Edite `SEU_NOME` e `SEU_EMAIL_VERIFICADO` em `.github/workflows/daily-pulse.yml`.
Em Settings → Actions → General → Workflow permissions, marque *Read and write permissions*.
