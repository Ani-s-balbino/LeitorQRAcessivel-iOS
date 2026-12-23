# Leitor QR Acessível (iOS)

Aplicativo para iPhone que ajuda pessoas cegas a localizar, enquadrar e ler um QR Code. A câmera traseira orienta a busca por voz (opcional), bipes e vibração até o código estar bem enquadrado. Depois da leitura, o aplicativo apresenta o conteúdo e oferece ações como abrir o link, copiar, compartilhar e ouvir novamente.

**Versão configurada no projeto:** 1.4.0 · **Licença:** GPL-3.0 · **Sistema mínimo:** iOS 16.0 ou superior.

Esta é a implementação para iPhone. A versão Android está no repositório [LeitorQRAcessivel](https://github.com/Ani-s-balbino/LeitorQRAcessivel).

## Recursos

- Busca guiada com avisos de direção, distância e inclinação.
- Feedback configurável: nenhum, bipes, vibração ou vibração com bipes.
- Voz opcional do aplicativo, além do suporte ao VoiceOver.
- Leitura de QR Code com ações para abrir, copiar, compartilhar e ouvir novamente.
- Pausar e retomar a busca e controlar a lanterna.
- Dicas para posicionar e capturar o código.
- Configurações, política de privacidade, termos e envio de feedback por e-mail.

## Identidade visual

A cor de destaque adaptativa segue a identidade Ameixa e Cacau: ameixa `#6D3F67` no tema claro e ameixa clara `#C69AC0` no tema escuro. O iOS continua utilizando as superfícies e cores de sistema, preservando aparência dinâmica, VoiceOver e preferências do usuário. A cor fica no asset `AccentColor`.

## Requisitos de desenvolvimento

- macOS com Xcode 15 ou superior.
- [XcodeGen](https://github.com/yonaskolb/XcodeGen), usado para gerar o projeto Xcode a partir de `project.yml`.
- iPhone com iOS 16 ou superior para validar câmera, feedback háptico e VoiceOver em dispositivo real.

## Gerar e abrir o projeto

No Terminal do macOS:

```bash
brew install xcodegen
xcodegen generate
open LeitorQRAcessivel.xcodeproj
```

No Xcode, selecione o scheme `LeitorQRAcessivel`, escolha um simulador ou iPhone conectado e configure **Signing & Capabilities** para executar no dispositivo.

## Integração contínua

O workflow em `.github/workflows/ios.yml` é acionado em `push`, `pull_request` e manualmente. Ele instala XcodeGen, gera o projeto e compila o aplicativo para o simulador iOS sem assinatura.

**Limite da automação atual:** o workflow verifica geração e compilação. O repositório não contém uma suíte XCTest ou testes de interface automatizados. Build bem-sucedido não comprova funcionamento da câmera, qualidade dos avisos, compatibilidade com VoiceOver nem comportamento em um iPhone real. A autora não consegue compilar o projeto no próprio ambiente, então a compilação feita pelo GitHub Actions é a única verificação feita até agora, e o aplicativo ainda não foi executado por ela em iPhone ou simulador.

Consulte o [roteiro de validação iOS](docs/VALIDACAO-IOS.md) para separar as verificações de build das verificações funcionais e de acessibilidade.

## Privacidade e segurança

Nenhum dado pessoal é coletado ou enviado, e a leitura do QR Code é feita no próprio aparelho. O conteúdo lido pode ser um endereço ou texto de terceiros; confira a origem antes de abrir links ou executar ações. Consulte a política disponível no aplicativo e o arquivo [SECURITY.md](SECURITY.md) para relatar vulnerabilidades.

## Versão Android

O projeto irmão para Android contém APK de teste, relatório de testes e documentação de versionamento: [Leitor QR Acessível para Android](https://github.com/Ani-s-balbino/LeitorQRAcessivel).

## Licença

Este projeto é distribuído sob a [GNU General Public License v3.0](LICENSE) (GPL-3.0). Você pode usar, estudar, modificar e redistribuir o código. Se distribuir uma versão modificada, ela também precisa ser publicada sob a GPL-3.0, com o código-fonte disponível.
