Sintaxe: GSQL_SetInt(const table[], const column[], value, const wherecolumn[] = "nullgsql", const where[] = "nullgsql")

caso seja usado "wherecolumn" e "where" como "nullgsql", ele fará a função de "insert" do sqlite, isto é, adicionar valores novos. Caso sejam utilizados, serão os where da função "update" do sqlite, isto é, alterar valores já existentes na tabela e coluna.

Exemplos de uso:

GSQL_SetInt("player", "level", 100, "nome", "Galarc_Hale");

Essa função alterará a coluna level do player com o nome "Galarc_Hale" para 100.

GSQL_SetInt("cupons", "codigo_cupom", 93121273);

Essa função adicionará na tabela cupons e coluna codigo_cupom, o número 93121273.