# Buzão — planejador de viagens de ônibus intermunicipal em MG

Encontra **todas as combinações de linhas de ônibus intermunicipais de Minas Gerais** entre duas cidades, inclusive com baldeações, e mostra as melhores opções para o dia escolhido.

🔗 **Acesse:** https://allantemponi.github.io/buzao/linhas_intermunicipais.html

## O problema

Muitas viagens entre cidades do interior não têm linha direta. Os sites de venda de passagem mostram, em geral, só os trechos que vendem, de poucas empresas. Montar uma viagem com baldeação entre linhas de empresas diferentes ainda é trabalho manual: consultar horário por horário e torcer para as conexões encaixarem.

Exemplo: **Belo Horizonte → Frutal** não tem linha direta. Existem centenas de combinações possíveis, e só algumas funcionam em cada dia da semana.

## O que a página faz

**Planejar viagem**
- Origem, destino e dia da partida
- Lista as combinações com até 1 baldeação além do mínimo necessário
- **Top 5** com tabela comparativa: saída, chegada estimada, tempo total, baldeações e linhas
- Critério de "melhor opção": menor tempo total (padrão), chegar mais cedo ou menos baldeações
- **Espera máxima por baldeação**: começa em 2 h; se nada couber, o limite é ampliado de 30 em 30 min até achar uma opção
- Descarta rotas que voltam por pontos já percorridos e baldeações inúteis
- **Mapa** com as 5 melhores opções

**Consultar linhas**
- Busca por número, nome ou cidade de parada
- Horários de ida e volta por dia da semana e itinerário completo

## Como os horários são calculados

Os dados oficiais trazem só o **horário de saída no ponto inicial** de cada linha. A passagem nos pontos intermediários e a chegada são **estimadas**:

1. Cada parada é associada às coordenadas do seu município.
2. A distância entre paradas é a distância em linha reta × 1,25, para aproximar a estrada.
3. O tempo é essa distância dividida pela velocidade média. O padrão é **67 km/h**, calibrado comparando com horários reais publicados de 11 viagens. O erro mediano ficou em torno de 5%, mas chega a 20–30% em rotas de serra ou com itinerário sinuoso.

Horários com **"~"** na página são estimativas. **Confirme com a empresa antes de viajar**, principalmente em conexões curtas.

## Fontes de dados

- **Linhas, itinerários e quadro de horários do transporte intermunicipal de MG**: arquivos `itinerario_inter.txt` e `quadro_horario_inter.txt` (1.069 linhas, 5.208 horários de partida), do órgão estadual que regula o transporte intermunicipal.
- **Coordenadas dos municípios**: [kelvins/municipios-brasileiros](https://github.com/kelvins/municipios-brasileiros).
- **Mapa de fundo**: Esri World Street Map (Esri, HERE, Garmin, OpenStreetMap), exibido com [Leaflet](https://leafletjs.com).

## Limitações conhecidas

- Os arquivos não trazem o **nome da empresa** operadora, **preços** nem tempo de viagem.
- 169 linhas não têm horário cadastrado.
- **Linhas interestaduais** (reguladas pela ANTT) não estão incluídas, embora algumas passem por cidades mineiras.
- Algumas baldeações sugeridas são em **trevos ou acessos de rodovia**, não em rodoviárias. Verifique se o ônibus para ali.
- O traçado no mapa liga as cidades em linha reta; ele não segue a estrada.

## Próximos passos

- Horários reais nos pontos intermediários (pedido via Lei de Acesso à Informação ou parceria com as empresas)
- Nome da empresa, local de embarque e preço por trecho
- Linhas interestaduais (dados abertos da ANTT)
- Página por rota ("Como ir de X para Y de ônibus")

## Como usar localmente

A página é um único arquivo HTML com todos os dados embutidos. Basta abrir `linhas_intermunicipais.html` no navegador. O mapa precisa de internet; o resto funciona offline.
