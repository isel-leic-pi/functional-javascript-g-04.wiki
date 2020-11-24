COVIDA - ROTAS

GET + /covida/games/topgames - Obter a lista dos jogos mais populares

200 - resultado (a definir)
400 - requisição inválida (sintaxe incorreta)
404 - não encontrado

GET + /covida/games/<game> - pesquisar jogos pelo nome

200 - resultado (a definir)
400 - requisição inválida (sintaxe incorreta)
404 - não encontrado

POST + /covida/groups/<group>/<description> - Criar grupo atribuindo-lhe um nome e descrição

201 - criado
400 - requisição inválida

PUT + /covida/groups/<group>/<description> - Editar grupo, alterando o seu nome e descrição

201 - criado
400 - requisição inválida

GET + "/covida/groups" - Listar todos os grupos


GET + /covida/groups/<group>/detalis- Obter os detalhes de um grupo, com o seu nome, descrição e nomes dos jogos que o constituem.
PUT + /covida/groups/<group>/<game> - Adicionar um jogo a um grupo

DELETE + /covida/groups/<group>/<game> - Remover um jogo de um grupo 
GET + /covida/groups/<group>/games/min/max - Obter os jogos de um grupo que têm uma votação média (total_rating) entre dois valores (mínimo e máximo) entre 0 e 100, sendo estes valores parametrizáveis no pedido. Os jogos vêm ordenadas por ordem decrescente da votação média.

