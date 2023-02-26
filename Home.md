# NumberTranslator 

Выполнение лабораторных работ по дисциплине "Групповая динамика"

# Функции программы

Перевод дробных чисел из 10 с.с. в 2 с.с. 

# Алгоритм

``
                string num = textBox1.Text;
                int round = 5;
   
                string result = ""; //Результат
                int left = 0; //Целая часть
                int right = 0; //Дробная часть
                string[] temp1 = num.Split(new char[] { '.', ',' }); //Нужна для разделения целой и дробной частей
                left = Convert.ToInt32(temp1[0]);
                //Проверяем имеется ли у нас дробная часть
                if (temp1.Count() > 1)
                {
                    right = Convert.ToInt32(num.Split(new char[] { '.', ',' })[1]); //Дробная часть
                }
                //Алгоритм перевода целой части в двоичную систему
                while (true)
                {
                    result += left % 2; //В ответ помещаем остаток от деления. В конце программы мы перевернём строку, так как в обратном порядке записываются остатки
                    left = left / 2; //Так как Left целое число, то при делении например числа 2359 на 2, мы получим не 1179,5 а 1179
                    if (left == 0)
                        break;
                }
                result = new string(result.ToCharArray().Reverse().ToArray()); //Реверсирование строки
                /*Не углублялся в ситуацию, но вдруг при реверсе появятся первые символы нули, а ведь их мы не пишем!
                Не знаю есть ли необходимость в этом цикле */
                while (true)
                {
                    int i = 0;
                    if (result[i] == '0')
                        result = result.Remove(i, 1);
                    else break;
                }
                //Проверяем есть ли у нас дробная часть, можно было бы проверить и так if(temp1.count()>1)
                if (right == 0)
                    textBox2.Text = result;

                //Добавляем разделить целой части от дробной
                result += '.';

                int count = right.ToString().Count(); // Нам нужно знать кол-во цифр, при превышении которого дописывается единичка

                for (int i = 0; i < round; i++)
                {
                    /*Умножаем число на 2 и проверяем, стало ли оно больше по количеству цифр, если да,
                    то в результат идёт "1" и первая цифра у right удаляется */
                    right = right * 2;
                    if (right.ToString().Count() > count)
                    {
                        string buf = right.ToString();
                        buf = buf.Remove(0, 1);
                        right = Convert.ToInt32(buf);

                        result += '1';
                    }
                    else
                    {
                        result += '0';
                    }
                }
                textBox2.Text = result;
``



# Экранные формы

## Вариант 1
![Макет1](https://user-images.githubusercontent.com/42639720/221436441-c5694495-e1a0-40f2-94a0-ffd2f56077ce.png)

## Вариант 2
![Макет2](https://user-images.githubusercontent.com/42639720/221436473-40b39dde-dcc3-4963-8cfc-8d68ba0a0802.png)

# Версии
## Версия 1.0
Релиз версии 1.0
