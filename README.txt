Indique MEI — MVP v3
=====================
- Logo oficial aplicado (se disponível) em assets/logo.png.
- Cadastro unificado com escolha pós-cadastro (Indicar | Publicar serviço).
- Página profissional separada (portfólio, atividades, veículo).
- Termos e Privacidade (rascunhos LGPD) atualizados: termos.html, privacidade.html.
- Domínio de referência: https://www.indiquemei.com.br

Publicação (GitHub Pages)
-------------------------
1) Suba todo o conteúdo na raiz do repositório (branch main).
2) Settings → Pages → Deploy from a branch, main, /(root).
3) Abra a URL gerada.

Estrutura de Código
-------------------
- index.html / institucional.html / taxas.html / register.html / requests_new.html / search.html / professional_profile.html / checkout.html
- dashboards: dashboard_professional.html / dashboard_indicator.html
- onboarding: onboarding_professional.html
- assets: styles.css (design), app.js (demo/localStorage), logo.png

Próximos Passos (Time)
----------------------
- Integrar PSP (Stripe/Mercado Pago) com split 90/2/8 e regras de parcelado.
- Autenticação (e-mail + OTP/WhatsApp) e recuperação de senha.
- Moderação de comentários e evidências (links + upload seguro).
- Consentimento LGPD (banner de cookies e opt-ins claros).
- Endpoint real para convites/indicações (referral codes).
