---
lang: pt-BR
title: Política de Privacidade do Spinroar
---

# Política de Privacidade do Spinroar

[한국어](/spinroar/ko/privacy) · [English](/spinroar/privacy) · [日本語](/spinroar/ja/privacy) · [繁體中文](/spinroar/zh-Hant/privacy) · [Español](/spinroar/es/privacy) · **Português** · [Deutsch](/spinroar/de/privacy) · [Français](/spinroar/fr/privacy)

- Data de vigência: 12 de janeiro de 2027
- Versão: 3

O Spinroar (doravante, “Jogo”) trata apenas os dados necessários para jogar. Não exigimos cadastro nem solicitamos e-mail, telefone, localização ou contatos. Se você vincular uma conta do Google ou da Apple em Ajustes, receberemos o e-mail, o nome e o endereço da foto de perfil fornecidos pelo Google ou pela Apple.

## 1. Dados tratados e finalidades

| Dados | Quando | Finalidade | Onde ou com quem |
|---|---|---|---|
| ID da conta anônima (gerado automaticamente) | Primeiro acesso | Diferenciar jogadores e conectar partidas | Supabase (autenticação) |
| Informações da conta vinculada (identificador da conta, e-mail, nome e endereço da foto de perfil fornecidos pelo Google ou pela Apple) | Ao vincular uma conta em Ajustes (opcional) | Entrar com a conta vinculada e continuar em outro dispositivo. O e-mail, o nome e a foto só são recebidos quando fornecidos | Supabase (autenticação) |
| ID público (`#` e 6 caracteres, calculado a partir do ID da conta) | Primeiro acesso | Identificação exibida aos outros jogadores | Dispositivo e adversários |
| Apelido, número de alterações, datas e horários | Ao alterar o apelido | Exibir nas telas de batalha e pareamento e limitar alterações | Supabase (dados da conta) |
| Pareamento: ID da conta, ID público, apelido, liga, poder do pião e fuso horário do aparelho | Durante a busca por adversário | Encontrar adversários da mesma liga e de um fuso horário próximo | Supabase Realtime e jogadores na mesma sala de espera |
| Conexão: endereço IP e endereços de rede candidatos (ICE) | Ao conectar a partida | Conexão direta entre dispositivos (WebRTC) | Adversário e servidor de retransmissão (TURN) |
| Dados da partida (comandos e estado do pião) | Durante a partida | Batalha em tempo real | Adversário (diretamente ou por retransmissão) |
| Registros de acesso (IP, data e hora) | Ao acessar o servidor | Operação e segurança do serviço | Registros dos servidores do Supabase e do provedor de TURN |
| Progresso: peças, moedas virtuais, baús, missões e números das transações de compras entregues | Durante o jogo (a cada 10 segundos e após cada partida) | Salvar o progresso e continuar em outro dispositivo ou após reinstalar o aplicativo | Supabase |
| Erros: local, descrição, versão do aplicativo, nome do sistema operacional do dispositivo e número de ocorrências | Quando ocorre um erro | Corrigir erros | Supabase |
| Verificação de uso indevido: divergências nos valores de moedas virtuais e compras | Quando os valores salvos não são plausíveis | Prevenir o uso indevido | Supabase |
| Compras: produto, número da transação na loja, valor e país | Na compra | Entregar produtos, evitar entregas em duplicidade e processar reembolsos | Apple / Google, Supabase |
| Estatísticas de uso: tipo de partida (1 contra 1, todos contra todos, amistoso), se o adversário era uma pessoa, resultado e desistência, versão do aplicativo, tipo de dispositivo (Android, iOS) e idioma | Durante o jogo | Análise de uso. Não são armazenadas com sua conta nem com seu endereço IP, e sim com o número de instalação abaixo | Supabase |
| Datas do primeiro uso das principais funções: primeira partida, vitória, amistoso, abertura de baú, melhoria e compra | No primeiro uso | Análise de uso. Somente a data é armazenada, com sua conta e o número de instalação | Supabase |
| Informações de instalação: número de instalação aleatório, origem da instalação (informações de instalação do Google Play e links criados pelo operador), dados do dispositivo (versão do sistema operacional, modelo, idioma e fuso horário) e dias em que o Jogo foi aberto | No primeiro acesso e, depois, uma vez em cada dia em que você abrir o Jogo | Análise da origem das instalações e do retorno dos usuários. Não lemos identificadores de publicidade (ID de publicidade do Android, IDFA do iOS) | Supabase |
| Dados de notificação (opcional): token de notificação (o endereço do aparelho que recebe os avisos), registro de ativação ou desativação das novidades e dos avisos noturnos, idioma e fuso horário | Ao aceitar a publicidade (novidades) na janela de aviso de caixas ou em Ajustes > Notificações | Enviar avisos de novidades e eventos, respeitar o horário noturno e confirmar o consentimento | Supabase; Apple e Google, que entregam as notificações |

O progresso fica salvo no servidor (Supabase), com uma cópia no dispositivo para o caso de queda de conexão. Por isso, o Jogo precisa de internet. A conta de convidado só existe neste dispositivo. Se você excluir o aplicativo, não poderá retomar o progresso mesmo que o reinstale. Se você vincular uma conta do Google ou da Apple em Ajustes > Conta, poderá continuar em outro dispositivo ou depois de reinstalar.

### O que seu adversário vê

- Os dispositivos dos jogadores se conectam diretamente (WebRTC), sem passar por um servidor. Durante a conexão direta, **seu endereço IP pode ser enviado ao dispositivo do adversário.** O IP pode revelar sua região aproximada ou seu provedor de internet.
- Se a conexão direta falhar, usamos um servidor de retransmissão (TURN). Esse servidor vê o IP, mas o conteúdo da partida é transmitido com criptografia (DTLS).
- Seu adversário e os outros jogadores na sala de espera do pareamento veem seu apelido e ID público.
- Os dispositivos dos jogadores calculam a partida e seguem o resultado do dispositivo do anfitrião.

## 2. Prestadores de serviços de tratamento de dados e transferências internacionais

| Destinatário | Atividade | País | Retenção |
|---|---|---|---|
| Supabase, Inc. | Autenticação anônima, dados da conta (apelido), sinais de pareamento (Realtime) e funções do servidor | República da Coreia (região da AWS em Seul). Funcionários nos EUA e em Singapura podem acessar para suporte | Até a exclusão da conta |
| Cloudflare, Inc. | Retransmissão de dados da partida se a conexão direta falhar e STUN | País onde fica o servidor da Cloudflare mais próximo de você (EUA etc.) | Não são guardados (somente durante a retransmissão) |
| Apple, Google | Distribuição do aplicativo, pagamentos e login com a conta vinculada, entrega de notificações | Estados Unidos e outros | Conforme a política de cada empresa |
| Google LLC | Entrega de notificações no Android (Firebase Cloud Messaging): Token de notificação do aparelho, ID de instalação do Firebase, título e conteúdo da notificação | Países onde o Google tem instalações (EUA etc.) | Notificações: até a entrega (no máximo 28 dias). O ID de instalação é excluído em até 180 dias após 270 dias sem uso ou após o pedido de exclusão |

Não vendemos dados. Somente quem aceitou receber novidades recebe avisos com novidades e eventos do Jogo (publicidade). Dentro do Jogo não há anúncios nem SDKs de publicidade ou análise de outras empresas. No Android, as notificações são entregues com o Google Firebase Cloud Messaging. As estatísticas de uso ficam armazenadas somente no servidor do operador (Supabase).

## 3. Retenção e descarte

- Conta anônima e apelido: até a exclusão da conta.
- Informações da conta vinculada: até você excluir a conta inteira. Os aplicativos do operador compartilham uma única conta de login.
- Pareamento: os dados desaparecem assim que você sai da sala de espera (não são salvos).
- Conexão: o Jogo não guarda esses dados após a partida.
- Progresso, registros de erros e verificações de uso indevido: até a exclusão da conta (apagados imediatamente ao encerrar a conta).
- Registros de acesso: 3 meses (Lei de Proteção do Sigilo das Comunicações da Coreia do Sul).
- Registros de reclamações ou disputas de consumidores: 3 anos (lei sul-coreana de comércio eletrônico).
- Estatísticas de uso, datas do primeiro uso e informações de instalação: 13 meses a partir do registro. Quando você exclui a conta, o vínculo com ela é removido e restam apenas estatísticas que não identificam você.
- Dados de notificação: o token é apagado assim que você desativa as novidades. O registro de ativação ou desativação é mantido até você excluir a conta.
- Pagamentos: mesmo após a exclusão da conta, mantemos dados que não identificam você (produto, valor, número da transação na loja e país) por 6 anos a partir do ano seguinte ao pagamento, para calcular a receita. Enquanto a conta existir, mantemos registros das compras entregues para evitar entregas em duplicidade.
- Mantemos os registros de compras exigidos por lei pelo prazo legal (lei sul-coreana de comércio eletrônico: 5 anos para registros de pagamento e fornecimento de bens).

## 4. Direitos dos jogadores

- Você pode alterar seu apelido em Perfil > Alterar nome no Jogo (uma vez por dia após a primeira alteração).
- Exclusão da conta: no Jogo, acesse Ajustes > Excluir conta > Excluir conta do Spinroar. Isso apaga de forma irreversível a conta de convidado deste dispositivo e todo o progresso, o apelido e os registros de erros e uso indevido do servidor. Os diamantes e as moedas restantes também serão perdidos. Você também pode solicitar a exclusão pelo contato abaixo. Se você vinculou uma conta, somente seus dados do Spinroar são excluídos e a conta de login é mantida. Para excluir a conta de login e seus dados em todos os aplicativos do operador, acesse Ajustes > Excluir conta > Excluir a conta inteira ou https://apps.dee3.me/account/.
- Você pode desativar as novidades a qualquer momento em Ajustes > Notificações. Os avisos de caixas são agendados somente no aparelho e não enviam nada ao servidor.
- Envie os pedidos de acesso, correção, exclusão ou suspensão do tratamento ao contato abaixo. Atenderemos sem demora.

## 5. Crianças

Não coletamos intencionalmente dados de menores de 14 anos. Se descobrirmos que tratamos dados de crianças, vamos apagá-los.

## 6. Medidas de segurança

- Usamos HTTPS para criptografar as comunicações com o servidor e DTLS para as partidas entre dispositivos.
- Restringimos o acesso aos dados no servidor ao titular da conta.

## 7. Responsável pela proteção de dados pessoais e contato

- Responsável pela privacidade: Donghyun Kim (diretor)
- E-mail: contact@dee3.me
- Telefone: 050-5070-5030 (República da Coreia)
- Operador: DDD (502-1 Ho 37, 56 Yongho 1-ro, Gunpo-si, Gyeonggi-do, República da Coreia (Dang-dong, Daelim Plaza))

Se você precisar denunciar uma violação de privacidade ou obter orientação sobre o assunto, pode entrar em contato com os seguintes órgãos coreanos:

- Centro de Denúncias de Violação de Informações Pessoais (개인정보침해신고센터): privacy.kisa.or.kr, 118 (na Coreia)
- Comitê de Mediação de Disputas sobre Informações Pessoais (개인정보분쟁조정위원회): www.kopico.go.kr, 1833-6972
- Divisão de Investigação Cibernética da Suprema Procuradoria (대검찰청 사이버수사과): www.spo.go.kr, 1301 (na Coreia)
- Departamento Cibernético da Agência Nacional de Polícia da Coreia (경찰청 사이버수사국): ecrm.police.go.kr, 182 (na Coreia)

## 8. Histórico de alterações

Avisaremos sobre mudanças nesta política nesta página e no Jogo 7 dias antes de entrarem em vigor.

| Data | Descrição |
|---|---|
| 25 de dezembro de 2026 | Primeira publicação |
| 12 de janeiro de 2027 | Fuso horário do aparelho incluído nos dados de pareamento |
| 12 de janeiro de 2027 | Dados de notificação usados para as novidades incluídos |

Texto anterior (versão 1, em inglês): https://apps.dee3.me/spinroar/history/privacy/1
