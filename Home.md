# Introduction

## Purpose

## Document conventions
1. numlib-API - набор экспортируемых библиотекой функций.
2. Протокол numlib - формат данных для взаимодействия с numlib-API из конченого приложения.
3. Строковое десятичное целое - пользовательское представление целого числа в виде строковой последовательности символов (десятичных чисел).
4. Двоичное целое - двоичное представление целого числа с разрядностью (количеством бит) зависящей от его размера.

## Intended Audience and Reading Suggestions

## Project scope

## References

# Overall Description

## Product perspective

## Product features

UML-sequence использования numlib в конечном приложении:

![](https://github.com/AlexMisha/numlib/blob/try-numlib-1.0/docs/images/numlib-principal.png)


## User classes and characteristics

## Operating environment
Intel х86-32

## Design and implementation constraints
Masm32

## User documentation

## Assumptions and dependencies

# System features

## System feature: NumlibData  

### Description and priority

Основная структура протокола numlib для передачи скалярных чисел в/из numlib-API в форматах:

1. Строковое десятичное целое
2. Двоичное целое

### Stimulus/Response sequences

аллоцируется NumlibDataAlloc 

деаллоцируется NumlibDataFree  

### Functional requirements

###### bType

Тип данных структуры.



###### bSize

Размер структуры. 

[## System feature:  ## Constants  bin equ 1 - данные в двоичной форме.  string equ 2 - данные в строковой форме.](https://github.com/AlexMisha/numlib/wiki/Home/_edit)

###### wBufSize

Размер памяти, который занимают данные на данный момент. 

###### dwBuffer

Указатель на буффер.

## System feature: NumlibDataAlloc  

### Description and priority

API аллокации структуры протокола numlib

### Stimulus/Response sequences

по требованию

### Functional requirements

1. Вход - Десятичное целое, не превышающее 8 знаков.
2. Выход - Двоичное целое, равное данному десятичному целому.

## System feature: NumlibDataFree  

### Description and priority

API деаллокации структуры протокола numlib

### Stimulus/Response sequences

по требованию

### Functional requirements

1. Вход - Двоичное целое.
2. Выход - Десятичное целое, равное данному двоичному целому. 

## System feature:

## Constants

bin equ 1 - данные в двоичной форме.

string equ 2 - данные в строковой форме.

# External interface requirements

## User interfaces

## Software interfaces

## Hardware interfaces

## Communication interfaces

# Non functional requirements

## Performance requirements

## Safety requirements

## Software quality attributes

## Security requirements

# Other requirements

## Appendix A: Glossary

## Appendix B: Analysis Models

## Appendix C: Issues list