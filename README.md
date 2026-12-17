# ManyMinds Comparador de Bases

Portal da ManyMinds que compara a configuração do **SAP Business One** entre bases do mesmo cliente
(produção, reforma, teste) e ajuda a deixar uma base igual à outra.

- Compara base com base e mostra o que é diferente e o que falta no destino.
- Gera Excel do que falta, com os campos da origem e o que fazer em cada item.
- Leva para a base de destino, pela Service Layer, o que foi aprovado, com simulação antes de gravar.

Roda no servidor do cliente como serviço do Windows e abre no navegador. Não precisa de Python nem de
nada instalado à parte.

## Baixar

Na página de [Releases](../../releases), baixe `InstalarComparador-<versão>.exe`.

Confira se o arquivo chegou inteiro, no PowerShell, na pasta onde ele foi salvo:

```powershell
(Get-FileHash .\InstalarComparador-1.0.0.exe).Hash
```

O resultado tem que ser igual ao SHA256 publicado no release.

> **Versão de teste.** A 1.0.0 ainda não tem assinatura digital: o Windows mostra "Editor desconhecido"
> (SmartScreen: "Mais informações" e depois "Executar mesmo assim"). Use em ambiente de teste até a
> versão final.

## Requisitos

- Windows Server com acesso de Administrador.
- Acesso do servidor à Service Layer e ao banco do SAP Business One (SAP HANA ou SQL Server).
- Um servidor por cliente.

## Instalar

1. Clique com o botão direito no `.exe` e escolha **Executar como administrador**.
2. Siga as telas: pasta, acesso (só neste servidor ou pela rede, porta padrão 8001), nome do cliente,
   usuário e senha do administrador do portal, banco do SAP (HANA ou SQL Server).
3. No fim aparece a **chave do portal**. Clique em Copiar e guarde no cofre da empresa. Ela abre as senhas
   do SAP guardadas pelo portal: sem ela, as bases precisam ser cadastradas de novo.
4. Abra pelo atalho **Abrir o Comparador** no menu Iniciar.

Se o servidor já tinha o portal antigo (instalação por `.bat`), o instalador oferece migrar: traz as bases,
o histórico, os usuários e a chave, e não apaga a pasta antiga.

## Atualizar

Rode o instalador da versão nova no mesmo servidor, como Administrador, e deixe **Atualizar** marcado. Ele
guarda uma cópia do programa e do banco, troca o programa e confere se o portal subiu. Se a versão nova não
subir, volta sozinho para a anterior.

Para trocar senha, usuários só leitura, porta ou acesso, rode o instalador de novo e escolha
**Alterar configuração**.

## Desinstalar

Use o atalho **Desinstalar ManyMinds Comparador** (na pasta do programa ou no menu Iniciar) ou a lista de
aplicativos do Windows. O serviço e a regra de firewall são removidos. Os dados só são apagados se você
responder **Sim** na pergunta final (o padrão é Não).

## O que fica no servidor

| O quê | Onde |
|---|---|
| Serviço do Windows | `ManyMindsComparador` ("ManyMinds Comparador de Bases") |
| Programa | `C:\Program Files\ManyMinds\Comparador` |
| Dados, configuração, backups e logs | `C:\ProgramData\ManyMinds\Comparador` (só Administradores e SYSTEM) |
| Menu Iniciar | grupo "ManyMinds Comparador de Bases" |
| Firewall (só com acesso pela rede) | regra "ManyMinds Comparador (porta N)" |

Para o suporte, o primeiro arquivo a mandar é `C:\ProgramData\ManyMinds\Comparador\logs\verificar.log`.

## Suporte

ManyMinds. Este repositório traz só o instalador e esta página; o código-fonte não é público.
