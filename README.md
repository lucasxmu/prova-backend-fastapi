
# Prova Backend - Lucas Meireles dos Santos

## Subir banco de teste
docker-compose up -d db_test

## Executar testes
pytest -v

## Saída esperada
================= 10 passed =================

## Isolamento
A fixture client cria as tabelas antes de cada teste e remove tudo ao final usando yield, create_all e drop_all.
