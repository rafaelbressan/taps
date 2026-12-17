# Modelo de ameaça: pareamento celular ↔ TAPS desktop

Revisado pelo **Tezos Core & Crypto** em 2026-09-13 (BRES-49), aprovado com
ressalva: quatro perguntas abertas na primeira versão tinham resposta, e uma
delas muda o desenho (PAKE em vez de TOFU por janela). Este documento já
incorpora as quatro respostas. Nenhum código de app usa este desenho antes da
revisão de implementação que o próprio Core & Crypto pediu como condição
adicional — a mesma barreira que já vale para qualquer canal autenticado do
TAPS (ver `deployment/OCTEZ-SIGNER.md`).

## O que muda

O BRES-48 entregou o TAPS desktop **sem superfície de rede nenhuma**: "sem
servidor, sem login, sem porta aberta" (`Cargo.toml` do app, `docs/README.md`).
O companion mobile (BRES-49) reabre essa porta: o celular do baker precisa
falar com o desktop pela rede que ele já usa (Wi-Fi local ou VPN como
Tailscale — decisão de Rafael, opção A, 2026-09-13). Este documento é sobre
essa porta: o que ela aceita, o que ela nunca aceita, e o que acontece quando
o celular pareado for roubado.

## O que este documento não decide

- **Quem assina.** Continua sendo o `octez-signer`, em host separado (Rafael,
  28/08, opção A). O celular aprova; o desktop pede a assinatura; o celular
  nunca vê a chave de payout nem a credencial de cliente do signer.
- **Layout de bytes de chave, KDF, cifra.** Isso é SPEC-0001, já revisada.
  Este documento reaproveita o que a SPEC-0001 já decidiu (ed25519, cofre do
  sistema operacional) e não reabre essa parte.

## Ativos protegidos

| Ativo | Por quê importa |
|---|---|
| Capacidade de **aprovar** um payout pendente | Não é capacidade de gastar — quem assina é o signer — mas é a capacidade de liberar um pedido de assinatura que o signer, sem o `--magic-bytes 0x03`, executaria |
| Saldo, histórico e detalhe por delegador | Dado financeiro do baker e dos delegadores dele |
| Comandos de ajuste (modo, comissão) | Mudam o resultado do próximo payout sem gastar fundos diretamente |
| Existência e endereço do TAPS na rede local | Hoje não descobrível; a porta nova cria uma superfície de varredura |

**Fora desta lista, de propósito:** a chave de payout e a credencial de
cliente do signer. Nenhum dos dois atravessa para o celular em nenhum
cenário — nem no pareamento, nem na aprovação, nem em erro.

## Atores e canal

```
[Celular Android]  <-- rede do baker (Wi-Fi/VPN) -->  [TAPS desktop]  --HTTPS mTLS-->  [octez-signer]
   aprova/rejeita          canal deste documento           pede assinatura
```

O celular nunca fala com o signer. Essa perna já é BRES-74/BRES-144 e não
muda.

## Fluxo de pareamento

Modelo: o mesmo problema que `adb pair` resolve — estabelecer confiança entre
dois dispositivos na mesma rede sem CA pública e sem digitar uma chave longa.

1. **Porta desligada por padrão.** O TAPS desktop só abre a porta de
   pareamento quando o baker pede explicitamente em Configuração → Pareamento
   ("permitir novo celular"). Fora dessa janela, a porta não escuta.
2. **Código curto, de uso único, com relógio.** O desktop gera um código
   (6 dígitos, como o padrão já visto no `adb pair`) e mostra também um QR —
   o app já tem o plugin **Barcode Scanner**, então o celular lê em vez de
   digitar. O código expira em poucos minutos e não pode ser reusado.
3. **SPAKE2, não TOFU por janela.** O código de 6 dígitos é a senha
   compartilhada de uma troca **SPAKE2** (crate `spake2`, mesma família
   RustCrypto/dalek já usada para ed25519 — protocolo de terceiro, nunca
   reimplementado aqui). Isso é diferente de só autenticar uma troca de
   chaves com o código: numa tentativa errada, o SPAKE2 não vaza nenhuma
   informação sobre o código, e cada tentativa exige uma sessão interativa
   completa — o mesmo motivo que torna o `adb pair` seguro. Celular e desktop
   derivam do SPAKE2 um segredo de sessão, usado só para autenticar a troca
   do passo 4 abaixo.
4. **Identidade de longo prazo em ed25519, canal em TLS mútuo.** Cada lado já
   tem (ou gera) um par ed25519 (`ed25519-dalek`, já no `Cargo.toml`, sem
   crate nova) como identidade de dispositivo. Pela sessão autenticada pelo
   SPAKE2, os dois lados trocam a chave pública ed25519 do outro. Toda
   conexão futura é **TLS mútuo** (rustls) com certificado autoassinado por
   dispositivo cuja chave é esse ed25519 — fixado por chave pública, não por
   CA, mesmo raciocínio do `ca.crt` do signer. Não se constrói framing ou
   cifra própria por cima do ed25519 cru: rustls já entrega AEAD, proteção
   contra replay e rekeying auditados.
5. **Fixação (pinning) do resultado.** Depois do pareamento, cada lado grava
   a chave pública TLS do outro. Toda conexão futura verifica contra essa
   chave fixada — aqui não há autoridade nenhuma, cada par se conhece
   diretamente.
6. **Revogação visível.** Configuração → Pareamento lista todo celular
   pareado, com a impressão digital da chave e a data do último acesso, e tem
   um botão "desparear" que funciona mesmo com o celular fisicamente ausente.

## O que o pareamento autoriza — e o limite explícito

Um celular pareado pode: ver saldo/histórico/detalhe, receber aviso, aprovar
ou rejeitar um payout pendente, mudar modo e comissão com confirmação.

Um celular pareado **nunca** pode: importar ou ver a credencial do signer,
mudar o endereço de payout, aumentar o teto por ciclo além do que o desktop
já tem configurado, ou pedir uma assinatura diretamente — todo pedido passa
pelas três verificações que já protegem o TAPS hoje (destino contra a lista
de delegadores, teto por ciclo, idempotência), descritas em
`OCTEZ-SIGNER.md`.

## Rede: os limites da porta nova

Espelhando as duas colunas que já existem para o signer:

| Precisa estar ligado | Por quê |
|---|---|
| Porta desligada até o baker pedir pareamento | Sem isso, a porta é alvo permanente na rede local |
| Aceitar só conexão de chave fixada | Sem isso, qualquer um na mesma Wi-Fi tenta falar com o TAPS |
| Limite de 5 tentativas de pareamento (código errado) | Ao atingir o limite, a porta de pareamento fecha e exige reabrir manualmente em Configuração → Pareamento — não é backoff por tempo. Soma com o SPAKE2: cada tentativa já é cara por natureza |
| Expiração do pareamento em 90 dias, além da revogação manual | Revogação manual é a primeira linha; o TTL é a rede de segurança para quando ela não acontece (celular roubado, desktop não avisado). Expiração força repareamento com código novo, não renovação silenciosa |
| Aprovação sempre pede biometria de novo, mesmo com o app aberto | É o critério de aceite da issue, e é a barreira real contra celular desbloqueado nas mãos de outra pessoa |

| Não pode entrar | Por quê |
|---|---|
| Push por serviço externo (FCM etc.) | Decisão de Rafael, 13/09: sem nuvem, sem conta Google, sem terceiro vendo payout |
| Porta aberta para a rede pública, fora da VPN/LAN do baker | O desenho pressupõe rede que o baker já controla, não a Internet |
| Listar celulares pareados para quem não pediu login nenhum | Paralelo ao `--allow-list-known-keys` que o signer proíbe |

## Cenário: celular pareado é roubado

Três camadas, nesta ordem:

1. **Bloqueio de tela do Android.** Pré-requisito de uso do app (critério de
   aceite já existente). Sem ele, tudo abaixo é secundário.
2. **Biometria por aprovação, não por sessão.** Mesmo com o app já aberto,
   aprovar um payout específico dispara um novo desafio biométrico. Um
   celular desbloqueado nas mãos de outra pessoa não basta.
3. **Revogação no desktop, com TTL de 90 dias como rede de segurança.** O
   baker despareia pelo próprio TAPS desktop, que ele continua controlando.
   Se o celular for roubado e o desktop não for avisado, a chave fixada
   continua válida até expirar em 90 dias ou alguém despareá-la — o que
   vier primeiro.

## O que este arranjo não protege

Como no `OCTEZ-SIGNER.md`, vale escrever o que não muda:

- Não protege contra um celular pareado, desbloqueado e com biometria já
  validada no momento exato do roubo — a janela entre desbloquear e o
  ladrão agir. É pequena, mas existe.
- Não elimina a superfície de rede nova — reduz para uma porta que só aceita
  chave fixada, não para zero. O TAPS deixa de ser "sem porta aberta" e passa
  a ser "porta fechada por padrão, aberta só para quem já provou identidade".
- Não substitui o `octez-signer` como o ponto que decide assinar. Mesmo com
  o pareamento inteiro comprometido, o pior caso é aprovar um payout que o
  próprio motor já calculou — dentro do teto por ciclo e da lista de
  delegadores que o TAPS já confere.

## Decisões do Tezos Core & Crypto (2026-09-13)

As quatro perguntas abertas da primeira versão deste documento foram
respondidas e já estão incorporadas acima:

1. **PAKE, não janela de tempo.** SPAKE2 com o código de 6 dígitos como
   senha compartilhada — ver passo 3 do fluxo de pareamento.
2. **TLS mútuo, com identidade em ed25519.** As duas opções não eram
   excludentes — ver passo 4.
3. **TTL de 90 dias**, além da revogação manual — ver "Cenário: celular
   pareado é roubado".
4. **5 tentativas, depois a porta fecha** e exige reabrir manualmente — ver
   tabela de rede acima.

**Condição que ainda vale antes do merge do PR de app:** revisão de código
da implementação do pareamento (não só do desenho) pelo Tezos Core & Crypto
— é superfície de rede nova e a primeira vez que o TAPS aceita conexão de
terceiro.
