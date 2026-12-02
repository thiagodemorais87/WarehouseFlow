# Roteiro de apresentação: ADMIN × OPERADOR

Tempo estimado: 4 a 5 minutos. Deixe o sistema rodando e o navegador aberto em `/login`.

Usuários de demonstração (senha de todos: `admin123`):

| Perfil | E-mail |
|---|---|
| ADMIN | `admin@warehouseflow.com` |
| GESTOR | `maria.gestora@warehouseflow.com` |
| OPERADOR | `joao.operador@warehouseflow.com` |

1. **Login com senha errada.** Entre com `admin@warehouseflow.com` e uma senha errada.
   Mostre a mensagem de erro (sem entrar).
2. **Login como ADMIN.** Entre com `admin@warehouseflow.com` / `admin123`.
   Mostre o menu completo, incluindo **Usuários**.
3. **Abrir `/usuarios` como ADMIN.** A página abre normalmente.
4. **Sair.** Clique em **Sair** e mostre que voltou ao login.
5. **Página privada sem login.** Digite `/produtos` na barra de endereço sem estar logado.
   O sistema redireciona para `/login`.
6. **Login como OPERADOR.** Entre com `joao.operador@warehouseflow.com` / `admin123`.
   Mostre que o menu é diferente do ADMIN.
7. **Mesma URL, perfil diferente.** Digite `/usuarios` na barra de endereço.
   O ADMIN abriu; o OPERADOR recebe **403**. Faça o mesmo com `/relatorios/movimentacoes`.
8. **Tarefas do operador.** Abra **Tarefas** e mostre que ele vê só as tarefas atribuídas a ele.
9. **Evidência automática.** No terminal, rode e mostre o resultado:

   ```
   python -m pytest tests/test_auth.py -v -p no:warnings -k evidencia
   ```

   Aparecem lado a lado `admin-201`, `gestor-201`, `operador-403` (produtos) e
   `admin-201`, `gestor-403`, `operador-403` (usuários).
10. **Fechamento.** Abra `docs/matriz-permissoes.md` e mostre que todas as rotas dão 401 sem login.

Plano B se algo falhar ao vivo: rode `python -m pytest -q -p no:warnings` e mostre a suíte verde.
