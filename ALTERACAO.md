1° App.js

- Removidas as telas: RegisterScreen, UserManagementScreen, EditUserScreen, RegisterUserScreen.
- Removido o ProfileStackNavigator e suas rotas internas.
- O tab "Perfil" agora abre diretamente ProfileScreen, sem navegação em stack.
- Simplificada a autenticação: agora só salva e remove o token (userToken) no AsyncStorage.
- Removido o método getUserData do contexto de autenticação.
- Código ficou mais enxuto e direto, com menos telas e navegação.

2° AuthContext.js

- O código agora faz autenticação mock localmente, sem depender de um serviço externo.
- O usuário autenticado é salvo no AsyncStorage.
- O método de logout foi simplificado para remover apenas o usuário.
- O método de login mudou de receber um objeto de resposta para receber email e senha diretamente.

3° ProfileScreen.js

- O novo código é mais completo, dinâmico e preparado para múltiplos tipos de usuário.
- Adiciona confirmação de logout e área de administração para admins.
- Usa dados reais do AsyncStorage, tornando o perfil mais flexível.
- Permite navegação para gerenciamento de usuários.
- Layout adaptado para rolagem e melhor experiência.

4° authService.js

- O serviço passou de um mock local para integração real com backend.
- Agora persiste dados no AsyncStorage.
- Adicionou várias funções para gerenciamento de usuários e autenticação.
- bImplementou tratamento de erros e validação de token.
- O código ficou mais robusto, seguro e pronto para produção.

5° robotService.js

- Agora as requisições exigem autenticação via token JWT.
- O tratamento de erros diferencia problemas de autenticação de outros problemas de conexão.
- O código ficou mais seguro, pois só usuários autenticados conseguem acessar os dados dos robôs.

6° DashboardScreen.js

Imports: Foi adicionada a importação de Alert do react-native, que é utilizado para exibir alertas de erro quando ocorre algum problema na carga de dados.
Função Alert: usada dentro do bloco de catch para exibir um alerta quando há falha na requisição de dados LoginScreen
O código começa com a importação de React, useState, e useContext, mas também inclui useEffect.