# Roteiro de validação do Leitor QR Acessível para iOS

Este documento separa o que a integração contínua verifica do que ainda precisa ser validado em simulador e dispositivo físico. Ele é um roteiro proposto. Os itens não devem ser marcados como aprovados sem execução e registro de evidência.

## 1. O que o CI verifica atualmente

O workflow `.github/workflows/ios.yml`:

1. executa em `macos-latest`;
2. instala XcodeGen;
3. executa `xcodegen generate`;
4. compila o scheme `LeitorQRAcessivel` para um simulador iOS com `CODE_SIGNING_ALLOWED=NO`.

O workflow não executa XCTest, UI tests nem validação com VoiceOver. Um build verde comprova apenas que o projeto foi gerado e compilado naquele ambiente.

## 2. Registro por execução

Para cada rodada, registre:

- data e hora;
- versão do aplicativo e commit;
- modelo do iPhone ou simulador;
- versão do iOS;
- versão do Xcode;
- estado do VoiceOver;
- permissões concedidas;
- resultado, evidência e defeitos encontrados.

Não registre QR Codes reais que contenham dados pessoais, tokens ou informações confidenciais. Use códigos sintéticos.

## 3. Roteiro funcional em dispositivo físico

- **IOS-001**. Ação: Abrir o aplicativo pela primeira vez. Resultado esperado: O app apresenta uma tela inicial utilizável e trata a permissão da câmera de forma compreensível. Evidência a registrar: Estado da permissão e mensagem anunciada.
- **IOS-002**. Ação: Conceder acesso à câmera. Resultado esperado: A visualização e a busca são iniciadas sem travar a interface. Evidência a registrar: Modelo do aparelho e resultado.
- **IOS-003**. Ação: Negar acesso à câmera. Resultado esperado: O app informa a dependência e orienta a pessoa sobre como recuperar o acesso, sem entrar em ciclo de erro. Evidência a registrar: Texto e anúncio da orientação.
- **IOS-004**. Ação: Procurar QR Code fora do centro. Resultado esperado: Os avisos de direção, distância e inclinação orientam a movimentação. Evidência a registrar: Sequência de avisos e comportamento observado.
- **IOS-005**. Ação: Aproximar e afastar o código. Resultado esperado: Os avisos mudam de forma coerente com a posição do código. Evidência a registrar: Condições de iluminação e distância aproximada.
- **IOS-006**. Ação: Ler um QR Code sintético. Resultado esperado: O conteúdo é reconhecido e apresentado. Evidência a registrar: Tipo de conteúdo e resultado, sem dados pessoais.
- **IOS-007**. Ação: Pausar e retomar a busca. Resultado esperado: O estado da busca é compreensível e a retomada funciona. Evidência a registrar: Ações e mensagens observadas.
- **IOS-008**. Ação: Acionar a lanterna. Resultado esperado: A lanterna liga e desliga quando disponível, com estado percebido pela pessoa. Evidência a registrar: Modelo do aparelho e resultado.
- **IOS-009**. Ação: Usar cada modo de feedback disponível. Resultado esperado: Nenhum, bipes, vibração e combinação produzem o comportamento selecionado. Evidência a registrar: Resultado por modo.
- **IOS-010**. Ação: Usar a voz do aplicativo ligada e desligada. Resultado esperado: A preferência é respeitada e não causa anúncios duplicados ou contraditórios com o VoiceOver. Evidência a registrar: Configuração e sequência de fala.
- **IOS-011**. Ação: Copiar e compartilhar o resultado. Resultado esperado: Cada ação executa o comportamento anunciado e não perde o conteúdo lido. Evidência a registrar: Resultado por ação.
- **IOS-012**. Ação: Abrir um link de QR Code sintético. Resultado esperado: O link só abre quando a pessoa aciona o botão correspondente. Em endereços http, o app avisa por voz que a conexão não é segura. Tel e mailto abrem exatamente como lidos no código. Evidência a registrar: Botão acionado, aviso falado e aplicativo aberto.

## 4. Roteiro com VoiceOver

- **VO-001**. Verificação: Abrir o app com VoiceOver ativo. Resultado esperado: O foco inicial chega a um elemento útil e identificado.
- **VO-002**. Verificação: Percorrer a tela por swipe. Resultado esperado: A ordem de leitura acompanha a sequência lógica da tarefa.
- **VO-003**. Verificação: Ouvir os controles de câmera, busca, pausa e lanterna. Resultado esperado: Nome, função e estado são anunciados de forma compreensível.
- **VO-004**. Verificação: Mudar o modo de feedback. Resultado esperado: A seleção é anunciada e pode ser identificada novamente.
- **VO-005**. Verificação: Receber avisos durante a busca. Resultado esperado: As mensagens importantes são anunciadas sem interromper indevidamente a interação nem se sobrepor à voz do app.
- **VO-006**. Verificação: Ler o resultado. Resultado esperado: O texto do QR Code pode ser percorrido e as ações são identificáveis.
- **VO-007**. Verificação: Abrir configurações, dicas e política. Resultado esperado: Os títulos e controles mantêm ordem de foco e nomes acessíveis.
- **VO-008**. Verificação: Aumentar o tamanho do texto nas configurações do sistema. Resultado esperado: Conferir se conteúdo e controles continuam legíveis e operáveis; registrar qualquer corte ou sobreposição.

## 5. Compatibilidade e condições

Repetir os testes críticos em pelo menos:

- um iPhone físico com a versão mínima suportada, quando disponível;
- um iPhone físico com a versão atual de iOS usada pela equipe;
- VoiceOver ligado e desligado;
- condições de luz e tamanhos de QR Code diferentes;
- câmera permitida e negada.

O simulador pode ajudar a verificar telas e navegação, mas não substitui testes de câmera, vibração, áudio e uso real.

## 6. Critérios de conclusão

Uma rodada só deve ser declarada concluída quando:

- todos os testes executados tiverem resultado registrado;
- falhas bloqueadoras tiverem issue reproduzível;
- testes não executados estiverem explicitamente marcados como pendentes;
- pelo menos uma rodada com VoiceOver tiver sido realizada em dispositivo real;
- a documentação indicar modelo, versão do iOS e commit testados.

Não use “testado com VoiceOver” quando a validação tiver ocorrido apenas no simulador sem VoiceOver ou por inspeção de código.


## 7. Evidência automatizada registrada — 23/12/2026

- **Workflow:** Build iOS, execução #22.
- **Execução:** https://github.com/Ani-s-balbino/LeitorQRAcessivel-iOS/actions/runs/51379016200
- **Commit:** \`cfcc232a0a69d22e1d20bf22bdfda6fe956fa5ec\`.
- **Runner:** macOS 26.7.3, imagem \`macos-26-arm64\`.
- **Xcode:** 26.6.
- **Resultado:** sucesso.
- **Etapas concluídas:** checkout, instalação do XcodeGen, geração do projeto e compilação para iOS Simulator com \`CODE_SIGNING_ALLOWED=NO\`.
- **Defeito corrigido:** o catálogo de assets não continha \`AppIcon\`; o Xcode interrompia a compilação com código 65. Foi adicionado \`AppIcon.appiconset\`, com imagem PNG 1024 × 1024 e manifesto do asset catalog.

Esta evidência comprova que o projeto gera e compila no runner citado. Não comprova instalação em iPhone físico, funcionamento da câmera, áudio, vibração, navegação real com VoiceOver ou comportamento de acessibilidade em dispositivo. Esses critérios continuam como validação pendente, não como aprovados.
