# Segurança

O Leitor QR Acessível (iOS) ajuda pessoas cegas a encontrar e ler QR codes com voz, bips e vibração. É um aplicativo SwiftUI para iOS 16 ou mais novo. O conteúdo de um QR code vem de terceiros e deve ser tratado como não confiável.

## Escopo

Esta política cobre o código deste repositório. Ela não cobre o iOS, o recurso de leitura da Apple (Vision), nem os sites e aplicativos que a pessoa abre a partir de um QR code.

## O que o aplicativo faz, conforme o código atual

- **Câmera:** usa a câmera traseira para procurar o QR code. O texto de permissão informa que nenhuma foto ou vídeo é gravado ou enviado.
- **Leitura:** é feita no aparelho, com o Vision. O código não usa chamadas de rede.
- **Sem conta e sem servidor:** não há cadastro, login nem coleta de dados. As preferências (vibração, bips e voz do aplicativo) ficam no aparelho, em `UserDefaults`.
- **Links:** só `http`, `https`, `tel` e `mailto` viram um link que pode ser aberto. Qualquer outro conteúdo (texto, Wi-Fi e outros esquemas) é apenas mostrado, copiado ou compartilhado, nunca aberto. O link só é aberto quando a pessoa toca no botão correspondente. Para endereços `http`, o aplicativo avisa que a conexão não é segura.
- **Copiar, compartilhar e feedback:** só acontecem quando a pessoa toca no botão. O feedback abre o aplicativo de e-mail da pessoa.
- **Dependências:** o aplicativo usa apenas as bibliotecas da Apple. O fluxo de compilação automática instala o XcodeGen pelo Homebrew e compila sem assinatura e sem segredos.

## Limitações conhecidas

- O aplicativo **não verifica se um site é seguro**. Não existe lista de bloqueio de endereços. Um comentário no arquivo `LeitorViewModel.swift` fala em "endereços bloqueados", mas o código não implementa esse bloqueio. A decisão de abrir o link é da pessoa.
- Os links `tel` e `mailto` são abertos exatamente como vieram no QR code, inclusive com parâmetros adicionais, por exemplo destinatários extras em um `mailto`.

## O que reportar

- Conteúdo de QR code que faça o aplicativo abrir algo sem o toque da pessoa, ou que abra um esquema diferente de `http`, `https`, `tel` e `mailto`.
- Conteúdo de QR code que quebre ou trave o aplicativo, ou que seja lido em voz alta de forma enganosa, por exemplo escondendo o destino real de um link.
- Uso da câmera ou de outra permissão além do necessário, ou envio de dados para fora do aparelho. O comportamento esperado hoje é nenhum envio.
- Dependência ou etapa do fluxo de compilação que baixe ou execute código sem verificação.
- Certificado de assinatura, perfil de provisionamento, credencial ou dado pessoal publicado por engano.

## Como reportar

1. Use a opção **Security**, depois **Report a vulnerability**, nesta página do repositório. Ela mantém o relato privado entre você e a mantenedora.
2. Descreva o que acontece, como reproduzir, a versão ou o commit afetado, o modelo do aparelho e a versão do iOS. Não coloque credenciais nem dados pessoais de terceiros no relato.
3. Não abra uma issue pública com detalhes que permitam explorar o problema.

## O que esperar

Os relatos são analisados pela mantenedora, que mantém este projeto sozinha e sem prazo contratual. Se o relato envolver um certificado ou uma credencial exposta, revogue-a você mesma antes de qualquer outra providência: remover o arquivo do histórico não desfaz a exposição.

## Versões com suporte

Apenas a versão mais recente, no branch principal, recebe correções.
