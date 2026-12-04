# Manual do Usuário — WarehouseFlow

## 1. Para que serve o sistema

O WarehouseFlow organiza a operação do armazém em um só lugar. Nele, você pode acompanhar indicadores, cadastrar produtos, controlar saldos por posição, registrar pedidos de recebimento e expedição, distribuir tarefas, calcular rotas de picking, consultar relatórios e administrar contas conforme o seu perfil.

Este manual descreve as funções disponíveis na interface web e orienta o uso passo a passo. Os nomes dos campos e botões correspondem às telas do sistema.

## 2. Acessar o sistema

### Endereço

No ambiente local validado, abra `http://127.0.0.1:8080/login`. Em uma instalação publicada em rede, use o endereço fornecido para aquele ambiente.

Para iniciar a instalação local a partir da pasta do projeto, o Docker Desktop deve estar aberto. No PowerShell, execute:

```powershell
docker compose up --build -d
```

Depois, abra o endereço acima no navegador. Para conferir se os serviços estão ativos, use `docker compose ps`. Para encerrar os containers sem apagar os dados do banco, use `docker compose down`. Não use a opção `-v` se quiser preservar os dados.

### Entrar

1. Abra a tela de login.
2. Digite o e-mail e a senha da sua conta.
3. Selecione **Entrar**.
4. Após a autenticação, use o menu lateral para abrir o Dashboard ou outro módulo permitido ao seu perfil.

O ambiente de demonstração inicializado pelo seed inclui estas contas:

| Perfil | E-mail |
|---|---|
| ADMIN | `admin@warehouseflow.com` |
| GESTOR | `maria.gestora@warehouseflow.com` |
| OPERADOR | `joao.operador@warehouseflow.com` |

No seed de demonstração, a senha inicial é `admin123` para essas contas. Use-a somente em demonstrações locais e substitua-a antes de utilizar dados reais. O banco pode ter sido alterado depois da inicialização; se a senha não funcionar, solicite a redefinição ao administrador do sistema.

### Sair

Selecione **Sair** no rodapé do menu lateral. A sessão será encerrada e o sistema abrirá novamente a tela de login. Se a sessão expirar, entre outra vez com sua conta.

## 3. Perfis e permissões

As permissões são verificadas pelo servidor, mesmo quando uma opção não aparece no menu.

| Operação | ADMIN | GESTOR | OPERADOR |
|---|---:|---:|---:|
| Consultar Dashboard, produtos, posições, estoque, pedidos e tarefas | Sim | Sim | Sim |
| Criar ou editar produtos e posições | Sim | Sim | Não |
| Excluir produtos e posições | Sim | Sim | Não |
| Criar, ajustar, movimentar estoque | Sim | Sim | Sim |
| Excluir registro de estoque | Sim | Sim | Não |
| Criar ou alterar pedidos e itens | Sim | Sim | Sim |
| Excluir pedidos | Sim | Sim | Não |
| Criar tarefas | Sim | Sim | Sim |
| Consultar e atualizar tarefas | Sim | Sim | Sim, somente as atribuídas ao próprio operador |
| Atribuir ou reatribuir tarefas | Sim | Sim | Não |
| Excluir tarefas | Sim | Sim | Não |
| Calcular rotas e consultar Relatório de Picking | Sim | Sim | Sim |
| Consultar Relatório de Pedidos e Movimentações de Estoque | Sim | Sim | Não |
| Abrir a tela Usuários e administrar contas | Sim | Não | Não |

## 4. Dashboard

O Dashboard é a visão geral da operação e fica disponível a todos os perfis autenticados.

1. Selecione **Dashboard** no menu lateral.
2. Consulte os cartões de total de produtos, unidades em estoque, produtos com menos de 15 unidades, pedidos pendentes, tarefas em andamento e redução média das rotas.
3. Consulte o gráfico de pedidos por status e a tabela de pedidos recentes.
4. Use **Ver estoque** para abrir o módulo Estoque, **Novo produto** para ir a Produtos ou **Ver todos** para abrir Pedidos.

Os valores refletem os dados presentes no banco. Um painel sem registros pode mostrar zero ou uma tabela vazia.

## 5. Produtos

Produtos define o catálogo usado em estoque e pedidos.

### Consultar e localizar

1. Abra **Produtos**.
2. Digite parte do nome ou do SKU no campo de busca.
3. Confira SKU, nome, descrição, peso e volume na tabela.

### Cadastrar

1. Selecione **Novo produto**.
2. Informe o **SKU** e o **Nome**; são obrigatórios.
3. Preencha, se desejar, **Descrição**, **Peso (kg)** e **Volume (m³)**.
4. Mantenha peso e volume iguais ou superiores a zero.
5. Selecione **Cadastrar produto** e confira a mensagem de resultado.

O SKU deve ser exclusivo. Se já estiver cadastrado, escolha outro ou edite o produto existente.

### Editar ou excluir

1. Use a ação **Editar** da linha do produto, altere os campos necessários e salve.
2. Para remover, selecione **Excluir**, confira o nome no diálogo de confirmação e confirme.
3. Produtos vinculados a estoque ou itens de pedidos não podem ser excluídos. Remova ou resolva os vínculos operacionais antes; o sistema preserva o cadastro quando há dependências.

## 6. Estoque

O módulo Estoque mostra o saldo de cada produto em cada posição.

### Consultar e cadastrar saldo

1. Abra **Estoque** e pesquise por nome do produto, SKU ou código da posição.
2. Para criar um registro, selecione **Adicionar ao estoque**.
3. Escolha um produto e uma posição cadastrados.
4. Informe uma quantidade inteira maior que zero e selecione **Salvar**.

### Registrar entrada, saída ou ajuste

1. Localize o registro na tabela.
2. Selecione **Entrada** para somar unidades ou **Saída** para retirar unidades.
3. Informe uma quantidade inteira positiva e confirme. Uma saída não pode exceder o saldo disponível.
4. Para corrigir diretamente o saldo, selecione **Ajustar**, altere a quantidade e salve.
5. **Excluir** remove o registro de estoque e só aparece para ADMIN e GESTOR. Confirme cuidadosamente antes de concluir.

### Consultar movimentações

ADMIN e GESTOR podem abrir a aba **Relatório de movimentações**. Informe datas, tipo de movimento, status do pedido ou ID do produto e selecione **Filtrar**. Use **Limpar filtros** para voltar à consulta completa ou **Exportar CSV** para baixar os registros exibidos.

## 7. Posições

Posições representa os locais físicos de armazenamento.

1. Abra **Posições**.
2. Pesquise por código, corredor ou rack. Use o filtro de armazém para restringir a tabela.
3. Para cadastrar, selecione **Nova posição** e escolha um armazém já existente.
4. Informe um código exclusivo; complete corredor, rack e prateleira e mantenha **Posição ativa** selecionado quando ela puder ser usada.
5. Selecione **Salvar**.
6. Use **Editar** para atualizar os dados ou **Excluir** para remover uma posição, confirmando a operação no diálogo.

Somente ADMIN e GESTOR podem criar, editar ou excluir posições. O código precisa ser único. Não exclua uma posição com saldo ou vínculo operacional.

## 8. Pedidos

Pedidos registra recebimentos e expedições. ADMIN, GESTOR e OPERADOR podem criar e alterar pedidos.

### Criar pedido

1. Abra **Pedidos** e selecione **Novo pedido**.
2. Escolha **Recebimento (INBOUND)** ou **Expedição (OUTBOUND)**.
3. Selecione **Adicionar item**, escolha um produto e informe uma quantidade inteira maior que zero. Inclua pelo menos um item.
4. Selecione **Criar pedido**.

### Consultar e administrar

1. Pesquise pelo número do pedido ou filtre por tipo e status.
2. Selecione **Detalhes** para conferir os itens.
3. Nos detalhes, use **Adicionar produto**, **Editar** ou **Remover** para administrar os itens, conforme as permissões e o estado do pedido.
4. Use **Alterar status** para escolher PENDING (pendente), PROCESSING (em processamento), COMPLETED (concluído) ou CANCELLED (cancelado).
5. A exclusão do pedido é restrita a ADMIN e GESTOR.

INBOUND representa recebimento; OUTBOUND representa expedição e pode ser usado na otimização por pedido.

### Relatório de pedidos

ADMIN e GESTOR podem abrir a aba **Relatório de pedidos**. Escolha as datas inicial e final, tipo e status; selecione **Filtrar** para atualizar os indicadores e a tabela. Use **Limpar filtros**, a paginação **Anterior/Próxima** ou **Exportar CSV** conforme necessário.

## 9. Tarefas

Tarefas organiza o trabalho associado aos pedidos. Os tipos disponíveis são PICKING (separação), PUTAWAY (armazenamento) e REPLENISHMENT (reposição).

### Criar tarefa

1. Abra **Tarefas** e selecione **Nova tarefa**.
2. Escolha o tipo e o pedido vinculado.
3. Selecione o operador responsável ou deixe sem atribuição.
4. Selecione **Criar tarefa**.

### Acompanhar e atualizar

1. Use a busca por número de tarefa ou pedido e os filtros de tipo e status.
2. Selecione **Detalhes** para conferir o pedido, responsável, status e data.
3. Selecione **Editar** para atualizar o status (PENDING, IN_PROGRESS ou COMPLETED). ADMIN e GESTOR também podem alterar o responsável.
4. OPERADOR visualiza e atualiza somente as tarefas atribuídas a si; não pode mudar o responsável nem excluir tarefas. A exclusão é restrita a ADMIN e GESTOR.

## 10. Otimização de rotas

O módulo apresenta três modos. O cálculo usa Nearest Neighbor para montar uma rota inicial e 2-opt para buscar melhorias locais; é uma heurística, não uma garantia de menor rota global.

### Otimização manual

1. Abra **Otimização** e mantenha **Otimização manual** selecionada.
2. Informe o identificador e as coordenadas X e Y do ponto de partida.
3. Selecione **Adicionar localização** para cada posição da rota. Informe identificador, X e Y; não repita identificadores.
4. Selecione **Otimizar rota**.
5. Compare a rota original, a sequência Nearest Neighbor e a rota 2-opt. Confira distâncias, redução, percentual, quantidade de posições e tempo.

### Otimização por pedido

1. Selecione **Otimização por pedido**.
2. Escolha um pedido OUTBOUND disponível na lista.
3. Selecione **Otimizar pedido**.
4. Confira as sequências e as métricas apresentadas. Se o pedido não tiver posições de estoque relacionadas, revise seus itens e o estoque cadastrado.

### Lote paralelo

1. Selecione **Lote paralelo**.
2. Digite os IDs dos pedidos OUTBOUND separados por vírgula.
3. Escolha **Workers (p)** (1, 2 ou 4) e informe **Repeats**, de 1 a 50. Para comparar tempos, use pelo menos 2 repetições.
4. Selecione **Otimizar lote**.
5. Compare T(1) sequencial, T(p) paralelo, speedup S(p), eficiência E(p) e as métricas de cada pedido.

Speedup compara o tempo sequencial ao paralelo; eficiência relaciona o speedup ao número de workers. Resultados variam conforme o ambiente e os dados.

## 11. Relatório de Picking

Todos os perfis autenticados podem consultar o histórico de otimizações.

1. Abra **Relatório de Picking**.
2. Consulte o total de otimizações, a redução média e a distância média economizada.
3. Filtre por data inicial/final, número do pedido ou origem.
4. Selecione **Limpar filtros** para remover os critérios.
5. Selecione **Exportar CSV** para baixar o relatório.

## 12. Usuários

A tela **Usuários** é exclusiva de ADMIN.

1. Abra **Usuários** para consultar nome, e-mail, perfil e situação das contas.
2. Pesquise por e-mail ou filtre por ADMIN, GESTOR ou OPERADOR.
3. Para cadastrar, selecione **Novo usuário** e informe nome, e-mail válido, senha de 6 a 72 caracteres e perfil.
4. Para editar, selecione **Editar**. É possível atualizar os dados e a situação da conta (Ativo/Inativo).
5. Para excluir, selecione **Excluir**, confira o nome e confirme.

Uma conta inativa não consegue entrar no sistema. Senhas são protegidas e não ficam visíveis na listagem. A recuperação de senha não é feita pelo próprio usuário; peça a um ADMIN para atualizar a conta.

## 13. Mensagens e solução de problemas

| Mensagem ou situação | O que fazer |
|---|---|
| Login não aceito | Confira e-mail e senha, sem espaços extras. Se a conta estiver inativa ou a senha tiver sido alterada, fale com um ADMIN. |
| Sessão expirada ou HTTP 401 | Entre novamente pela tela de login. |
| Acesso negado ou HTTP 403 | Sua função não permite a operação. Peça a um ADMIN que confirme as permissões da conta. |
| Registro não encontrado ou HTTP 404 | Atualize a tela e confira se o registro ainda existe. |
| Conflito ou HTTP 409 | Confira duplicidades e vínculos. Produtos, pedidos, posições e estoque podem ter dependências que impedem a exclusão. |
| Campo inválido | Confira campos obrigatórios, e-mail, quantidade inteira positiva e valores não negativos. |
| Tela não carrega | Atualize a página. No ambiente local, confira se Docker está ativo e se `docker compose ps` mostra os serviços em execução. |
| Lista sem resultados | Remova filtros, confira o texto pesquisado e confirme se existem dados cadastrados. |

As mensagens exibidas no formulário ajudam a identificar o campo ou a regra que precisa ser corrigida. Em uma instalação administrada por outra organização, procure o responsável pelo serviço quando o sistema estiver indisponível.

## 14. Perguntas frequentes

**Posso usar o sistema sem entrar?** Não. As telas operacionais exigem autenticação.

**O OPERADOR pode consultar relatórios gerenciais ou administrar usuários?** Não. Relatórios de pedidos e movimentações são restritos a ADMIN/GESTOR; a tela Usuários é exclusiva de ADMIN.

**Posso excluir um produto que já aparece no estoque ou em um pedido?** Não. Resolva os vínculos antes de tentar excluir; assim o sistema evita perder referências operacionais.

**A otimização garante sempre uma rota menor?** Não. Nearest Neighbor e 2-opt são heurísticas. Confira as métricas e considere que alguns conjuntos podem não apresentar redução.

**Como preservo os dados ao parar o ambiente local?** Use `docker compose down`, sem `-v`. A opção `-v` remove volumes e pode apagar os dados persistidos.

## 15. Glossário

- **ADMIN:** perfil administrativo com acesso à administração de usuários.
- **GESTOR:** perfil gerencial com acesso aos relatórios de pedidos e movimentações.
- **OPERADOR:** perfil operacional com restrições de administração e acesso apenas às próprias tarefas.
- **SKU:** código de identificação único do produto.
- **INBOUND / OUTBOUND:** recebimento / expedição.
- **PICKING / PUTAWAY / REPLENISHMENT:** separação / armazenamento / reposição.
- **Nearest Neighbor:** heurística que escolhe a próxima posição próxima.
- **2-opt:** melhoria local que testa alterações na sequência de uma rota.
- **HTTP 401 / 403 / 404 / 409:** autenticação necessária / permissão insuficiente / registro não encontrado / conflito com uma regra ou vínculo.

## Referências oficiais

[GitHub](https://github.com/thiagodemorais87/WarehouseFlow) | [Instagram](https://www.instagram.com/reel/Dgidj0YInqD/?utm_source=ig_web_copy_link&lqvp=MzRlODBiNWFlZA==&avpt=MzRlODBiNWFlZA==)
