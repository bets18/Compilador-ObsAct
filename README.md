# Compilador ObsAct

Trabalho final de Compiladores (INF1022, PUC-Rio, 2026.1), feito em dupla.

O ObsAct é uma linguagem pequena para automação de casa inteligente: você declara os dispositivos, escreve as condições e manda ligar, desligar ou avisar alguma coisa. A gente escreveu o analisador léxico e o sintático em Python, com a biblioteca SLY, e um transpilador que transforma o programa em código C.

## O que a linguagem aceita

- declaração de dispositivos e variáveis (que começam em 0)
- `se / entao / senao`, inclusive um dentro do outro, e condições ligadas com `&&`
- as ações `ligar`, `desligar`, `verificar` e `alerta`

Além do que o enunciado pedia, adicionamos:

- `agendar`, para rodar uma ação num horário (`agendar Celular 07:00`)
- `fechar`, para portas e cortinas
- `para todos: ...`, que manda o mesmo alerta para todos os dispositivos

## Como rodar

Precisa de Python 3, da SLY (`pip install sly`) e do GCC.

```bash
python main.py        # lê o teste.obsact e gera o saida.c
gcc saida.c -o saida
./saida               # no Windows: .\saida.exe
```

Para testar outro programa, é só editar o `teste.obsact`.

## Arquivos

- `obsact_lexer.py`: analisador léxico
- `obsact_parser.py`: analisador sintático
- `obsact_transpiler.py`: geração do código C
- `main.py`: junta as três partes

## Autores

Victor Hugo Moreira Brito e Rafaela Bessa
