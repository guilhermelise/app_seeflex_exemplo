# App Exemplo Seeflex

Projeto base para empresas que usam o Seeflex publicarem o próprio aplicativo na Play Store e na App Store.

O app abre o sistema web do Seeflex dentro de uma WebView e acrescenta:

- login nativo por usuário e senha, QR Code ou token, com links para "Esqueci minha senha" e "Entrar como Administrador";
- biometria (Face ID / digital) para manter o usuário conectado sem digitar a senha de novo;
- notificações push via Firebase Cloud Messaging;
- abertura de rotas do Google Maps, Waze e Telegram nos apps nativos;
- recarga automática do mapa quando o app fica mais de 60 segundos em segundo plano.

Feito em React Native 0.81, com a nova arquitetura ativa. Esta é a versão atual e recomendada para publicação.

---

## Antes de começar: o que é este app

O app é um **navegador com a marca da sua empresa**. Depois do login, tudo o que aparece (mapa, veículos, histórico,
alertas, relatórios, cadastros) é o próprio sistema web Seeflex, carregado dentro da WebView. É o mesmo que abrir o
endereço do sistema no Chrome ou no Safari do celular.

Por isso:

- **Não existe backend, banco de dados ou API do app.** Não há nada para hospedar nem configurar no servidor.
- **O app não armazena dados.** Usuários, veículos e todo o resto ficam no sistema web.
- **Se uma função funciona no navegador, funciona no app.** Mudanças no sistema aparecem no app sem precisar publicar
  nova versão.
- **Não existe ambiente de testes separado.** Os testes e a revisão das lojas usam o próprio sistema da empresa, com um
  usuário fornecido por ela.

### Quem cuida do quê

| Item | Responsável |
| --- | --- |
| Sistema web: servidor, login, mapa, rastreamento, dados dos usuários | Seeflex |
| Personalização do app (nome, ícone, identificadores, textos) | Você |
| Projeto Firebase do app e chave APNs do iOS (seção 3) | Você / empresa dona do app |
| Envio do JSON da conta de serviço do Firebase à Seeflex (seção 3) | Você / empresa dona do app |
| Contas de desenvolvedor na Google Play e na App Store, publicação e atualizações | Você / empresa dona do app |
| Usuário de teste para a revisão das lojas | Empresa dona do app |
| Declarações de privacidade nas lojas | Você (a seção 5 traz as informações) |

A Seeflex **não publica apps de terceiros** nas próprias contas de loja. Nenhum elemento da marca Seeflex precisa
permanecer no app.

---

## 1. Preparar o ambiente

| Ferramenta | Versão |
| --- | --- |
| Node | 20 ou superior |
| Android Studio | com JDK 17 e SDK 36 |
| Xcode | versão atual, só no macOS |
| CocoaPods | via `bundle install` (Gemfile do projeto) |

```sh
npm install
cd ios && bundle install && bundle exec pod install && cd ..
```

Rodar em modo de desenvolvimento:

```sh
npx react-native run-android
npx react-native run-ios
```

> No iOS, abra sempre o `ios/app_seeflex_exemplo.xcworkspace`, nunca o `.xcodeproj`.

---

## 2. Servidor

No `App.js`, a lista `urlsDisponiveis` define os servidores do app:

```js
const urlsDisponiveis = [
  {title: 'Nome do Servidor', url: 'https://suaempresa.seeflex.com.br'},
];
```

- **Um servidor:** o app acessa direto esse servidor.
- **Mais de um:** o usuário escolhe o servidor na tela de login.
- **Lista vazia:** o usuário digita a URL do servidor.

Pontos de atenção:

- Use sempre `https://`. O app troca `http://` por `https://` automaticamente, exceto em endereços de rede local (`192.168.`).
- Quando o usuário digita a URL, só são aceitos endereços `.seeflex.com.br` e `.goflex.net.br` (ver `src/services/urlUtils.js`).
- Se o cadastro do usuário no sistema tiver uma "URL para aplicativos" preenchida, o app passa a usar essa URL nos próximos acessos.

---

## 3. Notificações push (Firebase)

Cada app usa o **próprio projeto Firebase**, criado na conta Google da empresa dona do app. A Seeflex não cria nem
gerencia projetos Firebase de terceiros.

### Arquivos de exemplo

Os dois arquivos abaixo já estão no lugar certo, mas **com valores fictícios** (`xxxxx` e `00000`). Servem só para mostrar
onde cada arquivo fica e permitir compilar o projeto:

| Arquivo | Local |
| --- | --- |
| `google-services.json` | `android/app/google-services.json` |
| `GoogleService-Info.plist` | `ios/app_seeflex_exemplo/GoogleService-Info.plist` |

Com os arquivos de exemplo, o app compila e funciona normalmente, **mas não recebe push**. Para receber, os dois arquivos
precisam ser substituídos pelos reais.

### Como obter os arquivos reais

1. Crie um projeto em [console.firebase.google.com](https://console.firebase.google.com), com a conta Google da empresa
   dona do app.
2. No projeto, adicione um app **Android** com o mesmo `applicationId` e baixe o `google-services.json`.
3. Adicione um app **iOS** com o mesmo Bundle ID e baixe o `GoogleService-Info.plist`. Nos passos seguintes do assistente
   (adicionar SDK, código de inicialização), só avance: o projeto já tem tudo isso.
4. Substitua os arquivos de exemplo pelos baixados, **mantendo o mesmo nome e o mesmo local**. Cuidado ao baixar:
   às vezes o arquivo vem com `(1)` no nome ou sem a extensão.
5. **Só no iOS:** gere uma chave APNs no Apple Developer (Certificates, Identifiers & Profiles > Keys > Apple Push
   Notifications service) e cadastre no Firebase, em Configurações do projeto > Cloud Messaging > Configuração do app
   Apple, com o arquivo `.p8`, o Key ID e o Team ID. Sem essa chave, o push não chega no iPhone. A chave só pode ser
   baixada uma vez: guarde uma cópia em local seguro.

### Enviar a conta de serviço para a Seeflex

As notificações são enviadas pelo sistema Seeflex, que precisa de uma credencial do seu projeto Firebase para isso. Sem
ela, o app registra o aparelho, mas as notificações não chegam.

1. No console do Firebase, abra Configurações do projeto > **Contas de serviço**.
2. Clique em **Gerar nova chave privada**. Um arquivo `.json` será baixado.
3. Envie esse arquivo para a Seeflex, informando o nome da empresa. A Seeflex configura a credencial no sistema e avisa
   quando o push estiver ativo.

Cuidados:

- O arquivo dá acesso ao envio de notificações do seu projeto. **Não versione no repositório do app** e não compartilhe
  em canais públicos.
- Se gerar uma chave nova ou excluir a chave no console do Firebase, envie o novo arquivo para a Seeflex. Até a
  atualização, as notificações param de chegar.
- O JSON precisa ser do **mesmo projeto Firebase** dos arquivos `google-services.json` e `GoogleService-Info.plist`
  usados no app.

### Conferências

- O `package_name` do `google-services.json` precisa ser igual ao `applicationId` do Android. Se for diferente, o build do Android
  falha com `No matching client found for package name`.
- O `BUNDLE_ID` do `GoogleService-Info.plist` precisa ser igual ao Bundle ID do target no Xcode.
- No Xcode, em Signing & Capabilities, a capability **Push Notifications** precisa estar ativa. O projeto já tem o arquivo
  `app_seeflex_exemplo.entitlements` configurado.
- Não adicione o pacote `firebase-ios-sdk` pelo Swift Package Manager, mesmo que o guia do console do Firebase peça. O
  Firebase já vem pelo CocoaPods, e os dois juntos dão conflito no build.
- Push não funciona no simulador do iOS. Teste em um iPhone físico.
- No Android 13 ou superior, o app pede permissão de notificação na primeira abertura. Se o usuário negar, o push não
  aparece.

### Como funciona

- Ao chegar no mapa depois do login, o app grava o token do aparelho no cadastro do usuário (`fcm_token`).
- No logout, o token é apagado e o aparelho deixa de receber push daquele usuário.
- Ao tocar na notificação, o app abre a tela enviada pelo servidor.
- Cada usuário recebe push em um aparelho: o último que fez login.

### Testar o push

1. Faça login pelo app, em um aparelho físico.
2. No sistema, abra o cadastro do usuário que fez o login.
3. Se o registro do push deu certo, aparece um **ícone de sininho**. Clique nele para o sistema enviar uma notificação de
   teste.

Se o sininho não aparecer, o app não conseguiu registrar o aparelho: confira os itens de "Conferências" acima.

Se o sininho aparecer, mas a notificação não chegar, confirme com a Seeflex se a conta de serviço já foi configurada.

---

## 4. Permissões

| Permissão | Para quê |
| --- | --- |
| Câmera | Ler o QR Code de login |
| Localização | Centralizar o mapa nos cadastros de pontos de interesse e cercas |
| Face ID / biometria | Manter o usuário conectado |
| Notificações | Push |
| Galeria (iOS) | Anexar imagens no sistema |
| Armazenamento (Android antigo) | Baixar relatórios |

**Nenhuma permissão é usada em segundo plano.** A localização é pedida só com o app aberto, nas telas de cadastro de
pontos de interesse e cercas.

Pontos de atenção:

- **iOS:** a Apple recusa apps com textos de permissão genéricos ou em outro idioma. Revise as chaves
  `NS...UsageDescription` no `Info.plist` e escreva o motivo real de cada uma, citando o nome do seu app. O texto
  `NSPhotoLibraryUsageDescription` está em inglês e deve ser trocado.
- **Android:** os títulos e mensagens em `src/components/permissoes.js` citam "SeeFlex". Troque pelo nome do seu app.
- Se o seu app não for usar algum recurso, não remova a permissão sem testar: o sistema web pode precisar dela em
  alguma tela.

---

## 5. Privacidade (formulários das lojas)

Informações para preencher o "Segurança dos dados" da Google Play e o "Privacidade do app" da App Store:

| Pergunta | Resposta |
| --- | --- |
| Dados coletados pelo app | Localização precisa (só com o app em uso) e identificador do aparelho (token de push) |
| Para que são usados | Localização: centralizar o mapa nos cadastros. Token: enviar notificações |
| Localização em segundo plano | Não |
| Biometria (digital / Face ID) | Não é coletada. A validação é feita pelo sistema do aparelho, e o app recebe apenas se ela foi aceita ou não |
| Onde ficam os dados | Os dados dos usuários ficam no sistema web. No aparelho, o app guarda só a credencial da sessão, no armazenamento seguro do sistema (Keychain no iOS, Keystore no Android), protegida pela biometria quando disponível. Ela não é enviada a terceiros e é apagada no logout |
| Exclusão de conta | O app não cria contas. Os usuários são cadastrados e excluídos pela empresa no sistema |
| SDKs de terceiros | Firebase Cloud Messaging (push) |
| Rastreamento para publicidade | Não |

A política de privacidade (link público) é da empresa dona do app.
