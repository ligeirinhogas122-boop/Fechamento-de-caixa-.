# Fechamento de Caixa — versão inicial instalável

## O que esta versão faz
- Permite criar fechamentos diários e guardá-los no histórico.
- Permite abrir um fechamento e editar ou excluir com senha de edição.
- Inclui resumo financeiro, vendas pagas, pendências, quantitativo de produtos, controle de botijões e empréstimos de botijões/galões.
- Pode ser instalada como PWA quando publicada em um endereço HTTPS compatível.

## Limitação importante
Esta versão guarda os dados e a senha no armazenamento local do navegador (localStorage). Portanto, os dados NÃO são compartilhados entre aparelhos ou usuários e não há autenticação corporativa real. Não use como sistema oficial multiusuário até conectar um backend seguro com banco de dados, login e permissões no servidor.

## Como publicar
Hospede os arquivos em um serviço HTTPS (por exemplo, hospedagem estática). Depois abra o endereço no celular e use “Adicionar à tela inicial” / “Instalar app”. Para uso da equipe, configure antes o backend compartilhado e a autenticação.
