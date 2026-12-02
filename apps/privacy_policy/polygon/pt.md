# Política de Privacidade (Polygon Wallet)

_Última atualização: 2 de dezembro de 2026_

Esta Política de Privacidade aplica-se à **Polygon Wallet** (nome do pacote `com.normidar.polygon`, "a App"), uma carteira de autocustódia para a rede Polygon PoS publicada no Google Play e na App Store pelo programador **normidar** ("nós"). A App é uma aplicação independente e não foi criada pela Polygon Labs nem está afiliada a ela. Esta política explica que informações a App trata e de que forma.

## 1. Informações que recolhemos

**Não recolhemos informações de identificação pessoal**, como o seu nome, morada ou número de telefone, e a App não tem contas de utilizador.

A App trata as seguintes informações:

- **Chave privada e frase de recuperação**: são criadas ou importadas no seu dispositivo, cifradas e guardadas apenas nele (Porta-chaves do iOS / Android Keystore). Nunca são enviadas para nós nem para mais ninguém.
- **Endereço da carteira e dados da blockchain**: para mostrar os seus saldos e histórico e enviar transações, a App envia o seu endereço público e as transações que assina para os serviços de blockchain indicados na secção 4. As informações de uma blockchain pública (endereços, saldos, transações) são públicas por natureza e qualquer pessoa as pode ver.
- **Dados de utilização da App**: o Firebase Analytics recolhe estatísticas agregadas sobre a utilização das funcionalidades (por exemplo, que ecrãs são abertos e que ações são realizadas), juntamente com um identificador de instância da App e informações básicas do dispositivo (modelo, versão do sistema operativo, idioma e país aproximado). Nunca inclui endereços de carteira, chaves privadas, frases de recuperação nem montantes de transações. Pode desativar esta opção a qualquer momento nas Definições.
- **Informações de falhas**: se a App falhar, o Firebase Crashlytics recolhe o tipo e o local da falha, juntamente com o modelo do dispositivo e a versão do sistema operativo. Nunca inclui o texto das mensagens de erro nem nada que tenha introduzido. Ao desativar as estatísticas nas Definições, esta opção também é desativada.
- **Câmara**: utilizada apenas para ler códigos QR, no seu dispositivo. As imagens não são guardadas nem enviadas.
- **Autenticação biométrica ou do dispositivo**: é tratada pelo sistema operativo do seu dispositivo. A App apenas recebe a indicação de que a autenticação foi bem-sucedida ou não.

## 2. Como utilizamos as informações

- Para disponibilizar as funcionalidades da carteira (mostrar saldos e histórico, enviar tokens, ligar a dApps)
- Para perceber que funcionalidades são utilizadas e assim melhorar a App
- Para encontrar e corrigir erros e melhorar a estabilidade

## 3. Armazenamento e partilha de dados

- A sua chave privada, a frase de recuperação e as definições são guardadas apenas no seu dispositivo. Não operamos nenhum servidor que as armazene.
- Não vendemos as suas informações. Para além dos prestadores de serviços indicados na secção 4 e das dApps a que decida ligar-se, não partilhamos informações com terceiros.

## 4. Serviços de terceiros

- **Nós RPC da Polygon**: os pontos de acesso RPC públicos (dRPC, PublicNode, Tenderly, 1RPC), ou um URL RPC personalizado que adicione, recebem o endereço da sua carteira e as transações que envia, para ler saldos e difundir transações.
- **API do Etherscan** (Etherscan): recebe o endereço da sua carteira para consultar o seu histórico de transações. Política de privacidade: <https://etherscan.io/privacyPolicy>
- **WalletConnect** (Reown): ao ligar-se a uma dApp, os pedidos de ligação são retransmitidos através da rede WalletConnect, e o endereço da sua carteira só é partilhado com a dApp depois de aprovar a ligação. Nada é assinado sem a sua confirmação. Política de privacidade: <https://reown.com/privacy-policy>
- **CoinGecko**: a App obtém o preço do POL para mostrar valores em moeda fiduciária. Não é enviada nenhuma informação da carteira.
- **Firebase Analytics / Firebase Crashlytics** (Google LLC): estatísticas de utilização e relatórios de falhas, conforme descrito na secção 1. Política de privacidade: <https://policies.google.com/privacy>
- **Google Play / App Store**: a App verifica na loja se existem versões mais recentes da App.

Cada serviço trata os dados que recebe de acordo com a sua própria política de privacidade. Os pedidos a estes serviços são enviados através de ligações cifradas (HTTPS); um RPC personalizado com HTTP não cifrado só é aceite para um endereço da rede local.

## 5. As suas escolhas e eliminação de dados

- Pode desativar as estatísticas de utilização e os relatórios de falhas nas Definições a qualquer momento.
- Pode remover os dados da carteira do dispositivo na App ou desinstalando a App. Faça primeiro uma cópia de segurança da sua frase de recuperação: não a conseguimos recuperar por si.
- As transações já registadas na blockchain não podem ser eliminadas por ninguém.
- Como não guardamos nenhuma conta nem dados pessoais, não há nada que tenhamos de corrigir ou eliminar. Se tiver alguma questão, contacte-nos.

## 6. Privacidade das crianças

A App não se destina a crianças com menos de 13 anos e não recolhemos intencionalmente informações pessoais delas.

## 7. Alterações a esta política

Podemos atualizar esta Política de Privacidade periodicamente. As alterações serão publicadas nesta página.

## 8. Contacto

- **App**: Polygon Wallet (`com.normidar.polygon`)
- **Programador**: normidar
- **E-mail**: normidar7@gmail.com
