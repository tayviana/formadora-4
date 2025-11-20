Projeto: Formadora - Cidadania Digital (Cordova)
Arquivo gerado automaticamente para a Avaliação Formadora 4.

Requisitos do enunciado (extraídos do PDF):
- Tela inicial com nome e descrição do app.
- No mínimo 3 telas (início, conteúdo, ajuda/sobre).
- Uso de recursos multimídia (imagem, áudio ou vídeo).
- Implementação de função interativa (quiz, formulário, botão de denúncia, lista de dicas, etc.).
- Elementos de acessibilidade (texto alternativo, contraste adequado, fonte legível).
- Mensagem final de conscientização cidadã.
- Simular publicação: ícone e descrição para loja.
- Explicar assinatura digital e distribuição segura.
- Entregáveis: pasta do projeto Cordova + link; (se possível) arquivo .apk.

Critérios de avaliação resumidos:
- Planejamento (tema e alinhamento com cidadania) — 5,0
- Desenvolvimento técnico (uso do Cordova, navegabilidade, usabilidade) — 7,0
- Aplicação prática de conceitos (inclusão, ética, LGPD, sustentabilidade) — 5,0
- Apresentação e comunicação — 4,0
- Originalidade e impacto social — 4,0
(Total 25,0 pontos)

Como gerar o .apk localmente (passos):
1) Instale Node.js e Java JDK (versão compatível) e Android SDK / Android Studio.
2) Instale Cordova globalmente: npm install -g cordova
3) No terminal, vá para a pasta do projeto (a mesma que contém config.xml) e rode:
   cordova create formadora br.edu.formadora.cidadania Formadora
   (ou use esta pasta já pronta: a pasta 'www' contém o app)
4) Copie o conteúdo da pasta www para a pasta do projeto Cordova criada pelo comando acima, substituindo a pasta www original.
5) Adicione plataforma Android:
   cordova platform add android
6) Configure keystore para assinatura (ou use assinatura de debug para testes).
   Para assinar release: keytool -genkey -v -keystore my-release-key.jks -alias alias_name -keyalg RSA -keysize 2048 -validity 10000
7) Build:
   cordova build android --release
8) Assinar o .apk com jarsigner/apksigner usando o keystore gerado.
   Consulte documentação do Cordova/Android para detalhes.

Observação importante:
- Não consigo compilar o .apk neste ambiente. Entrego a pasta do projeto Cordova pronta para build (zip).
- Substitua os arquivos de mídia placeholders por arquivos reais antes de publicar.
