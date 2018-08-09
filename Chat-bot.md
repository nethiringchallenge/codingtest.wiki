# Chat-bot challenge

Console chat bot needs to be implemented.
 
## Basic scenario.
  
The application takes the answer strategy and file with answers as input. 
After initialization bot will start a dialog from the welcome phrase (default welcome) and waits for input.  
Bot answer on every input should follow "answer strategy". 
There are 3 answer strategies. You need to implement one of them and make it easy to add additional strategy if needed.
* **rand** – random choice of the answer; 
* **upseq** –  choose from top to bottom; 
* **downseq** – choose from bottom to top; 

Bot command line input should support two commands:

**calculate**: math expression
* Math expression only supports the addition of to non-negative numbers

* Math expression can have spaces
* Right answer: Я тебя полюбил — я тебя научу:  %результат% 
* Error in math expression:  У тебя в голове мозги или кю?! 
 
**strategy**: rand/upseq/downseq,  
* Answer: Как советовать, так все чатлане. Использую: %стратегия% 
* Error: У тебя в голове мозги или кю?! 
 
## Dictionary: 
* Has one line phrases. 
* Every phrase starts with > 
* Dictionary size is up to 1Gb 
 
## Dictionary example: 
```
> cat answers.txt 
> Товарищ, там человек говорит, что он — инопланетянин. Надо что-то делать… 
> Не надо булочной. Не надо справочной. 
> Gentlemen, sorry! We haven’t got money. 
> Люсенька, родная, зараза, сдались тебе эти… макароны… 
> Пошли, Скрипач, в открытый космос 
> Пацак пацака не обманывает. Это некрасиво, родной… 
> Ты не дрыгайся! Показывай свою гравицаппу. Если фирменная вещь — возьмём! 
> Это оголтелый расизм! 
> Привет! Как жизнь? 
> А Скрипач не нужен, родной. 
> Принеси песочку, родной. 
> Ищи себе другой ансамбль, дядя! 
> Я скажу всем, до чего довёл планету этот фигляр ПЖ! 
> Пацаки чатланам на голову сели!  
> Кю! 
> Дядя Вова. Цапу надо крутить, цапу. 
 > На! Сам делай! 
> Мне нельзя, я чатланин. 
> Уйди отсюда!!! Как советовать, так все чатлане, а как работать, так… 
> Женщину вынули, автомат засунули. 
> Strangers in the ку… 
> Всем лежать! Полчаса! 
```
 
 
##Feature check   
```
> talk_to_me -r rand -f ../answers.txt 
> [бот] Привет. Как дела на плюке? 
> [Я] Привет.  
> [бот] Люсенька, родная, зараза, сдались тебе эти… макароны… 
> [Я] calculate: 5+5 
>  [бот] Я тебя полюбил — я тебя научу: 10 
>  [Я] strategy: upseq 
> [бот] Как советовать, так все чатлане. Использую стратегию: upseq 
> [Я] посчитай: 5 № 5  
>  [бот] У тебя в голове мозги или кю?! 
 
```
   
## Advanced scenario
Add the following behavior: 
If there is no activity for N seconds the following message should be posted in chat: 
* На речке, на речке, на том бережо-очке, ку, Марусенька белые ыыыы!.. 
Implement subtraction/multiplication/division calculate commands
Implement other answers strategy
Implement multi-line phrases support in the dictionary
 
 
## The following is taken into consideration
* Commands error handling implementation
* Error handling of invalid dictionary file (binary file instead of the text file), spaces skipping 
* Big dictionary performance optimization
* Make it configurable chat bot special phrases
* Additional configuration, ability to easily extend chat bot commands, add new strategies, expressions, etc.

 
Dictionary - [answers.txt](https://github.com/nethiringchallenge/codingtest/blob/master/answers.txt)