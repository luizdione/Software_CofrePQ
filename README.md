# Cofre PQ — Criptografia Pós-Quântica para Documentos (Windows)

![Versão](https://img.shields.io/badge/versão-1.1.0-blue)
![Plataforma](https://img.shields.io/badge/plataforma-Windows%2010%2F11%20(64%20bits)-0078D6)
![Offline](https://img.shields.io/badge/rede-100%25%20offline-2ea44f)
![Licença](https://img.shields.io/badge/licença-PolyForm%20Strict%201.0.0-orange)

O **Cofre PQ** é um aplicativo portátil e gratuito para Windows que protege documentos
(`docx`, `pdf`, `xls`, `xlsx`, `txt` e `rtf`) com **criptografia pós-quântica híbrida**
(**ML-KEM-1024 + P-384**, **HPKE RFC 9180**, **AES-256-GCM** e **Argon2id**).
Funciona **100% offline**, sem conta, sem telemetria e sem precisar instalar Python.

> **Download gratuito (Windows 64 bits):** baixe a versão mais recente na aba
> **[Releases (`CofrePQ-1.1.0-win64.zip`)](https://github.com/luizdione/Software_CofrePQ/releases/latest)**.

![Janela principal do Cofre PQ](tela.png)

Este repositório é a **página oficial de distribuição do programa**: contém este guia, a licença
e, na aba **Releases**, o pacote compilado nativo em código de máquina para Windows 64 bits
(`CofrePQ-<versao>-win64.zip` acompanhado do comprovante `.sha256`). O código-fonte permanece
fechado.

---

## Principais recursos

- **Criptografia pós-quântica híbrida (padrão NIST FIPS 203 + RFC 9180):** combina
  **ML-KEM-1024** (resistente a computadores quânticos) com **ECDH P-384** (criptografia clássica
  consolidada), evitando ataques do tipo *"colher agora, decifrar depois"*. Para quebrar um
  arquivo sem a senha, um atacante teria de quebrar **ambos** os algoritmos.
- **Abre documentos `.pqc` sem gerar cópia na pasta:** ao digitar a senha, o Cofre PQ abre o
  arquivo diretamente no programa padrão do Windows (Word, Excel, leitor de PDF ou Bloco de
  Notas) a partir de uma área temporária isolada (fora do OneDrive, em modo somente leitura),
  **sem gravar nenhuma cópia descriptografada na pasta original**.
- **Destruição definitiva sem passar pela Lixeira:** ao clicar em **Encerrar e apagar** ou fechar
  o Cofre PQ, o arquivo temporário (e eventuais arquivos auxiliares criados pelo Office) é
  **sobrescrito com zeros e removido diretamente do disco**, sem ir para a Lixeira do Windows. Se
  o documento ainda estiver aberto no Word/Excel, o Cofre PQ avisa e aguarda o fechamento para
  apagar tudo automaticamente antes de sair.
- **Exportação somente quando você pedir:** caso realmente precise salvar uma cópia
  descriptografada fora do cofre, há o botão explícito **Salvar cópia…** durante a visualização.
- **Autossuficiente entre computadores:** cada arquivo `.pqc` carrega sua própria chave privada
  cifrada pela senha via Argon2id. Basta levar o arquivo `.pqc` e saber a senha para abri-lo em
  qualquer outro PC com o Cofre PQ.
- **Zero internet e zero instalação complexa:** não envia nenhum dado pela rede, não exige
  privilégios de administrador e já embute todas as bibliotecas necessárias.

---

## Como baixar, verificar e usar

**Requisitos:** Windows 10 ou 11 de 64 bits (~45 MB livres em disco). Não precisa de Python nem
de conexão com a internet.

### 1. Baixar e verificar a integridade (SHA-256)

1. Acesse **[Releases](https://github.com/luizdione/Software_CofrePQ/releases/latest)** e baixe
   `CofrePQ-1.1.0-win64.zip` e `CofrePQ-1.1.0-win64.zip.sha256`.
2. *(Recomendado)* Confira no PowerShell se o hash do arquivo baixado bate com o `.sha256`:

```powershell
Get-FileHash .\CofrePQ-1.1.0-win64.zip -Algorithm SHA256
```

3. Extraia o conteúdo do `.zip` para uma pasta permanente no seu computador (por exemplo,
   `C:\CofrePQ`). **Não mova o `CofrePQ.exe` sozinho** para fora da pasta: ele depende das
   bibliotecas que ficam ao lado dele.

> **Sobre o aviso do Windows SmartScreen:** na primeira execução, o Windows pode exibir *"O
> Windows protegeu o computador"*. Clique em **Mais informações** → **Executar assim mesmo**. Esse
> aviso aparece em aplicativos gratuitos distribuídos sem certificado comercial pago de assinatura
> digital — exatamente por isso publicamos o hash SHA-256 para verificação.

### 2. Criar atalho na Área de Trabalho (opcional)

Clique com o botão direito em `CofrePQ.exe` → **Mostrar mais opções** → **Enviar para** →
**Área de trabalho (criar atalho)**. Depois você poderá também **arrastar e soltar** documentos
diretamente em cima do ícone.

### 3. Criptografar um documento

1. Abra o `CofrePQ.exe` e clique em **Escolher arquivo…** (ou solte o arquivo no ícone).
2. Na primeira vez, crie uma **senha forte** (mínimo de 12 caracteres — uma frase de quatro ou
   cinco palavras funciona muito bem). Ela vale para todos os novos documentos.
3. Clique em **Criptografar**. O aplicativo grava `<nome>.pqc` na mesma pasta e **não altera** o
   arquivo original.
4. *(Opcional)* Depois de conferir que o `.pqc` abre normalmente com sua senha, você pode excluir
   o documento original sem proteção.

### 4. Abrir um documento `.pqc` (sem criar cópia na pasta)

1. Escolha o arquivo `.pqc` (ou solte-o sobre o ícone do Cofre PQ).
2. Digite a senha e clique em **Abrir documento**.
3. O documento abre automaticamente no aplicativo padrão (Word, Excel, leitor de PDF, etc.) em
   modo somente leitura, **sem gravar nenhuma cópia na pasta do `.pqc`**.
4. Ao terminar a leitura, feche o documento no Word/Excel e clique em **Encerrar e apagar** (ou
   simplesmente feche o Cofre PQ). O arquivo temporário é sobrescrito com zeros e excluído em
   definitivo, sem passar pela Lixeira.

> **Atenção:** **sem a senha não há como recuperar os arquivos.** Não existe botão de "esqueci
> minha senha", porta traseira nem servidor remoto. Guarde sua senha em local seguro.

---

## Como seus arquivos ficam protegidos

| Camada | Padrão adotado | Papel na segurança |
|---|---|---|
| **Encapsulamento de chave** | **HPKE (RFC 9180)** com **ML-KEM-1024 (FIPS 203)** + **ECDH P-384** | Proteção híbrida pós-quântica + clássica |
| **Derivação de chave de sessão** | **HKDF-SHA384** vinculado ao cabeçalho autenticado (`info`) | Impede troca de cabeçalhos ou pedaços entre arquivos |
| **Cifragem do documento e nome** | **AES-256-GCM** (cifragem autenticada) | Confidencialidade e integridade contra qualquer bit alterado |
| **Proteção da chave privada** | **Argon2id** (256 MiB de RAM, 3 passadas, 4 faixas) + **AES-256-GCM** | Torna ataques de força bruta lentos e caros; normalização Unicode NFC para acentos |
| **Integridade de leitura** | **SHA-256** cobrindo todo o arquivo `.pqc` | Distingue dano acidental em disco/pendrive de senha incorreta |
| **Gravação e leitura segura** | Escrita atômica com releitura SHA-256 + visualização efêmera em `%TEMP%` com sobrescrita por zeros | Nunca gera arquivos corrompidos pela metade e evita cópias desprotegidas na pasta ou nuvem |

As primitivas criptográficas provêm da biblioteca consolidada
[`cryptography`](https://cryptography.io) (OpenSSL 3 / Rust). O aplicativo em si não passou por
auditoria independente de terceiros; a resistência prática contra acesso não autorizado depende
diretamente da força da senha escolhida pelo usuário.

> **Nota técnica sobre discos SSD:** ao encerrar uma visualização temporária, o Cofre PQ
> sobrescreve o conteúdo do arquivo temporário com zeros e o exclui diretamente do sistema de
> arquivos (sem passar pela Lixeira). Em unidades SSD modernas com *wear-leveling*, o controlador
> do hardware gerencia o remapeamento físico de blocos; para máxima proteção em máquinas
> compartilhadas, recomenda-se manter o **BitLocker** (criptografia de disco do Windows) ativado.

---

## O que sai do seu computador

**Nada.** O Cofre PQ não possui código de rede, não faz atualizações automáticas, não coleta
telemetria e funciona integralmente desconectado da internet. A chave pública local fica salva
apenas no seu perfil (`%USERPROFILE%\CofrePQ\chave.json`) e a chave privada nunca é gravada em
texto claro no disco.

---

## Licença

Gratuito para uso pessoal e não comercial (uso pessoal, pesquisa, ensino, instituições públicas e
sem fins lucrativos), sob a licença **PolyForm Strict License 1.0.0**.

- **Permitido:** baixar e usar gratuitamente para fins pessoais e não comerciais.
- **Não permitido:** distribuir cópias, modificar, realizar engenharia reversa, criar obras
  derivadas ou utilizar comercialmente sem autorização prévia por escrito do autor.

Programa de computador protegido pela Lei nº 9.609/98; autor único, sem vínculo institucional.
Texto completo da licença em [LICENSE](LICENSE).

As licenças das bibliotecas de terceiros embutidas no pacote compilado acompanham a pasta
`licencas\` dentro do `.zip` (nenhum componente GPL ou AGPL é redistribuído no pacote).

```text
Required Notice: Copyright Luiz Dione Barbosa De-Melo (https://github.com/luizdione/Software_CofrePQ)
```

Autor: **Luiz Dione Barbosa De-Melo** — dúvidas ou relatos de problema podem ser abertos na aba
*Issues* deste repositório.
