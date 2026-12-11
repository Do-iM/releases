---
title: Política de Privacidade do Intervi
lang: pt-BR
---

# Política de Privacidade do Intervi

> Esta é uma tradução. Em caso de divergência com a versão em coreano, prevalece a versão em coreano.

A DDD (doravante, o "Operador") trata os dados pessoais dos usuários do Intervi (면저비, doravante, o "Serviço") de acordo com a Lei de Proteção de Dados Pessoais da Coreia e demais leis aplicáveis. Esta política explica quais dados o Operador coleta e por quê, como os utiliza e quando os elimina.

- Data de vigência: 29 de novembro de 2026
- Versão: 1

[English](../privacy) · [한국어](../ko/privacy) · [日本語](../ja/privacy) · [繁體中文](../zh-Hant/privacy) · [Español](../es/privacy) · [Deutsch](../de/privacy) · [Français](../fr/privacy)

## 1. Dados pessoais coletados e forma de coleta

### No cadastro

| Item | Obrigatoriedade | Forma de coleta |
|---|---|---|
| Identificador da conta Google ou Apple, endereço de e-mail | Obrigatório | Login com Google ou Apple |
| Nome (como o entrevistador chama o usuário; não precisa ser o nome verdadeiro), área de atuação e cargo | Obrigatório | Informado pelo usuário |

### Durante o uso do Serviço

| Item | Obrigatoriedade | Descrição |
|---|---|---|
| Currículo: gênero, anos de experiência, formação, detalhes da experiência profissional, certificações e idiomas | Opcional | Usado para adaptar as perguntas de entrevista e as cartas de apresentação. |
| Cartas de apresentação e respostas escritas no assistente de carta | Escrito pelo usuário | É o próprio conteúdo do Serviço. |
| Vagas (empresa, setor, atividades, requisitos, diferenciais) | Escrito pelo usuário | Ao inserir um link, o dispositivo do usuário baixa a página e lê o texto. |
| Configurações da entrevista, perguntas dos entrevistadores e respostas do usuário, resultados da avaliação | Escrito pelo usuário / automático | É o próprio conteúdo do Serviço. |
| Entrada por voz | Opcional (permissão do dispositivo) | No modo microfone, o reconhecimento de fala do dispositivo converte a fala em texto. O Operador não recebe gravações, apenas o texto convertido como resposta. O reconhecimento de fala em si segue a política do fabricante do dispositivo (Apple ou Google). |
| Energia restante (recebida em versões anteriores) e histórico de uso, número de respostas sugeridas usadas por entrevista | Automático | Usado para gerenciar a cobertura da assinatura e a energia restante. |
| Registros de assinatura (produto, número da transação, data de expiração) | Ao assinar | Os pagamentos são processados pelo Google Play e pela App Store. O Operador não recebe dados do meio de pagamento, apenas as informações do recibo necessárias para confirmar a transação. |
| Token de notificação push, tipo de dispositivo (Android ou iOS) | Opcional (permissão do dispositivo) | Usado para avisar que a avaliação da entrevista foi concluída. |
| Conteúdo enviado em "Enviar feedback", versão do app, tipo de dispositivo, idioma da interface | Escrito pelo usuário | Usado para responder a contatos e melhorar o Serviço. |
| Registros de uso do Serviço, data e hora de acesso, endereço IP | Automático | Registrados automaticamente pelo servidor. Usados para verificar erros e prevenir uso indevido. |

## 2. Finalidades do uso dos dados pessoais

- Identificação do usuário e confirmação da intenção de cadastro
- Prestação do Serviço, incluindo entrevistas simuladas com IA e sua avaliação, respostas sugeridas e geração de cartas de apresentação
- Envio de notificação de conclusão da avaliação da entrevista
- Fornecimento de assinaturas (Basic e Pro) e processamento de reembolsos
- Resposta a contatos, verificação de erros e melhoria do Serviço

## 3. Informações visíveis a outros usuários

O Serviço não tem funções para compartilhar informações com outros usuários. Nenhuma informação fica visível a outros usuários.

## 4. Período de retenção e eliminação

Os dados pessoais são eliminados sem demora quando o usuário solicita a exclusão pelos meios descritos no item 7. No entanto, nos casos abaixo, os dados são mantidos pelo período indicado e depois eliminados.

| Dados mantidos | Período | Motivo |
|---|---|---|
| Registros de compras e assinaturas | Mantidos enquanto a conta de login existir, mesmo após a exclusão da conta do Intervi; eliminados na exclusão da conta completa | Para não aplicar a mesma transação duas vezes e para restaurar assinaturas e compras restantes |
| Registros de pagamento (produto, valor, número da transação na loja, horário do pagamento) | 6 anos a partir do ano seguinte ao pagamento. Mantidos mesmo após a exclusão da conta; nesse caso, o vínculo com a conta é removido e eles ficam em uma forma que não identifica o usuário | Lei de Proteção ao Consumidor no Comércio Eletrônico da Coreia (registros de pagamento e fornecimento de bens, 5 anos), Lei Básica de Tributos Nacionais da Coreia |
| Registros de reclamações ou solução de controvérsias de consumidores | 3 anos | Lei de Proteção ao Consumidor no Comércio Eletrônico da Coreia |
| Registros de acesso | 3 meses | Lei de Proteção do Sigilo das Comunicações da Coreia |

Na eliminação, os dados são apagados do banco de dados do servidor de forma que não possam ser recuperados.

## 5. Contratação de terceiros para o tratamento e transferência internacional

Para prestar o Serviço, o Operador confia o tratamento de dados pessoais às empresas abaixo.

| Destinatário | Atividade confiada | Dados transferidos | País de destino | Período de retenção |
|---|---|---|---|---|
| Supabase, Inc. (infraestrutura de servidores: Amazon Web Services) | Operação do banco de dados, do login e das funções do servidor | Todos os itens do item 1 desta política | República da Coreia (região AWS de Seul). Equipes dos Estados Unidos e de Singapura podem ter acesso durante o suporte operacional | Até a exclusão da conta ou o fim do contrato |
| Anthropic, PBC | Perguntas e avaliação das entrevistas, respostas sugeridas, geração de cartas de apresentação, organização de vagas | Nome (como o usuário é chamado), área, currículo, cartas de apresentação, vagas, perguntas e respostas das entrevistas | Estados Unidos | Excluídos em até 30 dias a partir do recebimento (até 2 anos se houver suspeita de violação da política de uso, ou pelo período exigido por lei). Não são usados para treinar IA |
| Google LLC | Login com Google, envio de notificações push no Android (Firebase Cloud Messaging), verificação de pagamentos no Google Play | Identificador da conta, token push, conteúdo da notificação, informações do recibo | Estados Unidos | Imediatamente após o envio ou conforme a política do Google |
| Apple Inc. | Login com Apple, envio de notificações push no iOS (APNs), verificação de pagamentos na App Store | Identificador da conta, token push, conteúdo da notificação, informações do recibo | Estados Unidos | Imediatamente após o envio ou conforme a política da Apple |

- Momento e forma da transferência: os dados são enviados por comunicação criptografada (HTTPS) sempre que o usuário utiliza o Serviço.
- Se não quiser a transferência internacional, o usuário pode deixar de usar o Serviço e excluir sua conta. Nesse caso, porém, não poderá usar o Serviço.

## 6. Compartilhamento de dados pessoais com terceiros

O Operador não fornece os dados pessoais do usuário a terceiros, exceto nos casos descritos no item 5. No entanto, poderá fornecê-los quando autoridades de investigação ou outros órgãos os requisitarem por procedimento legal, nos termos da lei.

## 7. Direitos do usuário e como exercê-los

O usuário pode exercer os direitos abaixo a qualquer momento.

- **Acesso e correção**: é possível ver e editar currículo, cartas de apresentação e vagas no app.
- **Exclusão**: é possível apagar entrevistas e cartas de apresentação no app.
- **Excluir conta do Intervi**: em Configurações > Excluir conta > Excluir conta do Intervi, no app, é possível apagar todos os dados do Intervi. A conta de login e os demais apps do Operador que usam a mesma conta continuam ativos.
- **Exclusão da conta (revogação do consentimento)**: em Configurações > Excluir conta > Excluir conta completa, no app, ou na página de exclusão de conta na web (https://apps.dee3.me/account/), é possível apagar a conta de login e os dados de todos os apps do Operador. Isso pode ser feito mesmo depois de desinstalar o app.
- **Recusa de notificações**: é possível desativar as notificações nas configurações do dispositivo.
- **Recusa da entrada por voz**: é possível desativar as permissões de microfone e reconhecimento de fala nas configurações do dispositivo. Nesse caso, basta digitar as respostas.

Excluir a conta do Intervi ou a conta completa não cancela automaticamente a cobrança da assinatura na loja. Cancele a assinatura no gerenciamento de assinaturas do Google Play ou da App Store.

As solicitações também podem ser feitas pelos contatos abaixo, e o Operador as atenderá no prazo previsto na legislação aplicável. Representantes legais ou pessoas com procuração também podem fazer solicitações.

## 8. Dados pessoais de crianças

O Serviço só pode ser usado por pessoas com 14 anos ou mais. Se for constatado o uso por menor de 14 anos, a conta e os dados serão excluídos.

## 9. Como os dados pessoais são protegidos

- Toda a comunicação é criptografada (HTTPS).
- O banco de dados é protegido por regras de acesso por usuário, para que ninguém além do próprio usuário possa ler seu currículo, suas cartas de apresentação e seus registros de entrevista.
- O Operador não armazena senhas dos usuários (usa apenas login com Google e Apple).
- As permissões de administração do servidor são concedidas apenas ao mínimo de pessoas, e as chaves de administração não são incluídas no app.

## 10. Encarregado de proteção de dados e contato

- Encarregado de proteção de dados: Kim Donghyeon (representante)
- E-mail: contact@dee3.me
- Telefone: 050-5070-5030
- Operador: DDD (502-1 37, Daelim Plaza, 56 Yongho 1-ro, Gunpo-si, Gyeonggi-do (Dang-dong), República da Coreia)

Para denunciar violações de dados pessoais ou obter orientação, é possível contatar os órgãos abaixo.

- Centro de Denúncias de Violação de Dados Pessoais (KISA): privacy.kisa.or.kr, 118 (sem código de área)
- Comitê de Mediação de Conflitos sobre Dados Pessoais: www.kopico.go.kr, 1833-6972
- Divisão de Investigação Cibernética da Procuradoria-Geral Suprema: www.spo.go.kr, 1301 (sem código de área)
- Departamento de Investigação Cibernética da Agência Nacional de Polícia: ecrm.police.go.kr, 182 (sem código de área)

## 11. Alterações desta política

Ao alterar esta política, o Operador publicará as alterações nesta página.

- 29 de novembro de 2026: primeira vigência (versão 1)
