# Ponto Dekcasa

Controle de ponto da **Dekcasa — Cama, mesa e banho**. Sistema independente do Ponto GoBox:
banco de dados, logins, site, painel e APK próprios. Nada aqui altera o sistema da GoBox.

- **Painel do administrador** (computador): `index.html` — Agora, Relatório (quinzenal/mensal), Escala, Equipe, Acessos.
- **Tela de ponto** (celular da loja): `ponto.html`, empacotada no app Android `ponto-dekcasa.apk` (pacote `br.com.dekcasa.ponto`).

## Implantação (uma vez só)

### 1. Firebase (servidor de login e banco de dados)
1. Acesse https://console.firebase.google.com → **Adicionar projeto** → nome `ponto-dekcasa` (pode desativar o Google Analytics).
2. **Authentication** → Começar → Método de login **E-mail/senha** → Ativar.
3. **Firestore Database** → Criar banco de dados → modo produção → local `southamerica-east1 (São Paulo)`.
4. Firestore → aba **Regras** → apague tudo, cole o conteúdo de `firestore.rules` → Publicar.
5. Engrenagem → **Configurações do projeto** → Seus apps → ícone `</>` (Web) → nome `painel` → Registrar.
   Copie os valores de `firebaseConfig` para `web/config.js`, no lugar de cada `COLE_AQUI`.

### 2. GitHub (site do painel + geração automática do APK)
1. Crie um repositório novo **público** chamado `ponto-dekcasa` (separado do `ponto-gobox`).
2. Envie todos os arquivos desta pasta para a branch `main` (incluindo a pasta oculta `.github`).
3. No repositório: **Settings → Pages → Source: GitHub Actions**.
4. Aba **Actions**: o fluxo "Publicar site e APK" roda sozinho (uns 5 minutos).

Endereços depois de publicado (troque `SEU-USUARIO`):
- Painel: `https://SEU-USUARIO.github.io/ponto-dekcasa/`
- Tela do celular: `https://SEU-USUARIO.github.io/ponto-dekcasa/ponto.html`
- APK: botão **Baixar APK** na aba Acessos do painel.

### 3. Liberar o site no Firebase
Firebase → Authentication → **Configurações → Domínios autorizados** → Adicionar `SEU-USUARIO.github.io`.

### 4. Primeiro acesso
Abra o painel. Na primeira vez ele pede para criar a conta principal de administrador.
Depois: aba **Equipe** (funcionários e códigos) → aba **Acessos** (criar acesso do celular) → instalar o APK.

O manual completo (PDF) foi entregue junto com o projeto.

## Diferenças em relação ao Ponto GoBox
- Identidade visual Dekcasa (grafite + degradê laranja, logo e ícone próprios).
- Relatório abre na **quinzena atual**; botões Quinzena atual / Quinzena anterior (1ª = dia 1–15, 2ª = dia 16–fim do mês).
- **Folha de pagamento** para imprimir ou salvar em PDF: uma página por funcionário, totais e campo de assinatura.
- Sem o agendamento "manter acordado" e sem a cópia do site de consulta (são da GoBox).
- Chave de assinatura do APK própria (`android/app/dekcasa-ponto.keystore`). Guarde-a: atualizações do app precisam dela.
