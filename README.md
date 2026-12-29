# Screen Match — aula 01 (JPA)

Aplicativo de console de um curso da Alura (disciplina 3355): busca séries e
episódios na API do **OMDb** e persiste no **PostgreSQL** com Spring Data JPA.

## O que é

- Spring Boot 3.1 **sem web** (Java 17) + Spring Data JPA + PostgreSQL.
- `ScreenmatchApplication` implementa `CommandLineRunner` e abre um menu no
  terminal com três opções: buscar série, buscar episódios por temporada e
  listar séries buscadas.
- `ConsumoApi` chama o OMDb com `java.net.http.HttpClient`; `ConverteDados`
  (Jackson) transforma o JSON em records (`DadosSerie`, `DadosEpisodio`,
  `DadosTemporada`).
- Entidades `Serie` e `Episodio`, enum `Categoria` (mapeia os gêneros do OMDb)
  e `SerieRepositoy extends JpaRepository<Serie, Long>`.
- A dependência da API da OpenAI está no `pom.xml`, mas o código ainda não a usa.

## Como rodar

Requer um PostgreSQL local com o banco `series` e usuário/senha `postgres`
(configurado em `src/main/resources/application.properties`):

```bash
./mvnw spring-boot:run
```

## Estrutura

```
src/main/java/br/com/cti/screenmatch/
├── ScreenmatchApplication.java   # CommandLineRunner + menu
├── principal/Principal.java      # lógica do menu
├── model/                        # Serie, Episodio, Categoria, DadosXxx
├── repository/SerieRepositoy.java
└── service/                      # ConsumoApi, ConverteDados
```

## Observações

- `listarSeriesBuscadas` lista a lista em memória (`dadosSeries`), não o banco.
- `SerieRepositoy` está com typo (falta o "r") — mantido como está.