# ATLAS

Sistema de controle de estoque e materiais, em construção.

## O problema

Em operações de suprimentos, saber o que existe em estoque, onde está e quando vai faltar depende de planilhas dispersas e conferência manual. O ATLAS nasce para centralizar esse controle com histórico rastreável de cada movimentação.

## Escopo do MVP

- Cadastro de materiais com código, descrição, unidade e estoque mínimo
- Entrada e saída de materiais com registro de quem movimentou e quando
- Saldo calculado a partir do histórico de movimentações, nunca editado diretamente
- Alerta visual de material abaixo do estoque mínimo
- Busca e filtro por código, descrição e categoria
- Exportação do estoque e do histórico em CSV

## Modelo de dados inicial

- `materiais`: id, codigo, descricao, unidade, categoria, estoque_minimo
- `movimentacoes`: id, material_id, tipo (entrada/saida), quantidade, responsavel, criado_em
- Saldo = soma das entradas menos soma das saídas, calculado por consulta SQL

## Stack planejada

React, Vite, Node.js, Express, APIs REST e banco relacional com SQL.

## Status

Em construção. Este repositório começa pelo README e pelo modelo de dados; o código entra em fases, com dados fictícios de demonstração. Nenhum dado operacional real é usado neste projeto.

## Autor

Márcio Patrick — suprimentos e logística em aviação, desenvolvimento Full Stack, dados, automação e IA.
