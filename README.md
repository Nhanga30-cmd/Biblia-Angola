# Biblia sagrada ao 
Cria uma app que ajuda  os angolanos a lerem a palavra de Deus em línguas  racionais 

Etapas
Etapa	Objetivo	Duração	Pronto quando
0. Preparação	Ambiente a funcionar e licença pedida	Semana 1	npm test passa na tua máquina
1. Dados e API	Uma tradução completa importada e validada	Semana 2	db:validate sem erros e 20 versículos conferidos à mão
2. App: núcleo	MVP offline num telemóvel real, em 3 sprints (compilar e ler; pesquisa e favoritos; definições e dispositivos fracos)	Semanas 3 a 5	Alguém que nunca viu a app lê, pesquisa e guarda um favorito sozinho
3. Qualidade	Pesquisa sem acentos, testes, CI verde, relatório de erros	Semanas 6 a 8	Uma semana de uso sem fechos inesperados
4. Beta fechado	Teste interno na Google Play com 20 a 50 testadores	Semanas 9 a 11	Sem erros críticos abertos
5. Lançamento v1.0	Licença confirmada, política de privacidade, lojas	Semanas 12 e 13	Instalável a partir da loja
6. Evolução	Destaques, partilha como imagem, novas traduções, áudio	Contínuo	Segundo o backlog

Cada etapa tem tarefas com os comandos exatos, um entregável e um critério de conclusão. O ficheiro inclui ainda a rotina semanal de cada sprint e a definição de "pronto" para qualquer tarefa.

Estado de hoje
Feito e testado: esquema SQL, API (12 testes a passar), validação de dados e conversor CSV.
Escrito, mas nunca executado: a app Flutter (ainda não compilou), a CI e o Docker.
Pendente: o texto real e a licença da tradução, que bloqueiam a publicação.
