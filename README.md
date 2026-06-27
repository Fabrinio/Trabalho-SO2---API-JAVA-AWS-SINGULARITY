# Sports Events System — Singularity + AWS + API Java

Trabalho da disciplina SO2 — FAETERJ Petrópolis

## Tema
API Java conteinerizada com Singularity e executada na AWS (EC2)

## Estrutura
- `/src` — código fonte da API Java (Spring Boot)
- `/frontend` — frontend Angular
- `/singularity` — arquivo de definição (.def) e imagem do container (.sif)

## Tecnologias
- Java 17 + Spring Boot
- MySQL
- Angular
- Singularity (SingularityCE 4.1.1)
- AWS EC2 (Ubuntu 24.04 LTS)
- Nginx

## Como executar
1. Build da API: `mvnw clean package -DskipTests`
2. Build do container: `singularity build football-api.sif singularity/football-api.def`
3. Subir na EC2 via scp e rodar:
\`\`\`
singularity run \\
  --env SPRING_DATASOURCE_URL="jdbc:mysql://localhost:3306/football_db?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true" \\
  --env SPRING_DATASOURCE_USERNAME="admin" \\
  --env SPRING_DATASOURCE_PASSWORD="football123" \\
  football-api.sif
\`\`\`

## Autor
Lucas Fabrinio
