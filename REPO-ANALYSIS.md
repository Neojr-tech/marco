# Análise interna — doorlessai/stickman-video-director

Data da análise: 2026-12-28  
Commit analisado: `3503241e51c3eeb2566a22f6adb92796934ca7d8`

## O que foi baixado
A primeira clonagem completa falhou por desconexão TLS. A segunda, esparsa (`skills` + `docs`), concluiu, mas ainda ocupou cerca de 1,5 GB porque a skill inclui biblioteca de áudio, exemplos, referências visuais e assets dos estilos.

## Estrutura
- `SKILL.md` curto (70 linhas), funcionando como roteador para mais de 100 referências detalhadas.
- 20 estilos: A1–A10 (Model Engine, modelos externos de vídeo) e B1–B10 (Code Engine, renderização local).
- Centenas de scripts Python/JavaScript, exemplos, testes e gates de qualidade para legenda, voz, movimento, contato físico, deriva de estilo e revisão do MP4 final.
- Biblioteca de áudio B com 774 efeitos/transições, 31 músicas e 85 frases musicais curtas, segundo o índice do projeto.

## Licenças
- Código/documentação do repositório: MIT, uso comercial permitido, mantendo aviso de copyright e licença ao redistribuir partes substanciais.
- Áudios não são relicenciados pelo MIT. Cada gravação mantém sua licença. Muitas músicas são CC BY 4.0 e exigem atribuição, link da licença e descrição das alterações no vídeo/descrição. Itens CC0 não exigem atribuição obrigatória. Se usarmos qualquer áudio da biblioteca, registrar crédito por arquivo.

## Dependências e riscos
- O fluxo completo sugere provedores externos opcionais para imagem, vídeo e voz (por exemplo Google Flow, APIMart, Gemini e OpenSpeaker), inclusive links de parceiros/afiliados. Isso conflita com a preferência de Nel de fazer tudo só com o Muse, sem gerenciar modelos externos.
- O novo B6 Studio inclui binários nativos para Linux, macOS e Windows. Não foram executados nesta análise. Não há necessidade de usá-los porque nosso renderizador próprio já foi aprovado; qualquer teste futuro deve ser isolado e precedido de revisão de origem/hash.
- Vários estilos são inspirados em canais/marcas conhecidos. Usar princípios de direção e qualidade, não copiar personagem, identidade ou assinatura visual de terceiros.
- Instalar a skill inteira como está traria complexidade, peso e instruções voltadas a outros agentes/provedores. Não é necessário para o fluxo atual.

## O que vale aproveitar
- Amostra curta e aprovação antes da série.
- Sincronização de legendas pelas pausas/tempos reais da voz.
- Revisão do MP4 codificado, folha de contato e quadros-chave.
- Controle de consistência do personagem e deriva de estilo.
- Registro de créditos/licenças por áudio utilizado.
- Kit posterior de título, descrição, comentário fixado e capa, adaptado aos shorts verticais.

## Recomendação para Nel
Manter o pipeline próprio já aprovado, inspirado nos princípios B6/B2 para humor e curiosidade e B10 para suspense, com personagem original colorido e, no suspense, o personagem de giz criado por Nel. Não instalar a skill integralmente nem depender dos provedores externos ou binários do repositório.
