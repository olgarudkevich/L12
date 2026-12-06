<img width="974" height="91" alt="image" src="https://github.com/user-attachments/assets/a08e7a08-43f5-46c6-af92-f9e322040b71" />

 # Опис алгоритму
 Вхідні дані: всередині обробника button1_Click створюється двозв'язний список std::list<double> із початковими дійсними числами.
  Відображення початкового стану: listBox1 очищується та заповнюється елементами початкового списку через .ToString().
  Обробка списку: прохід ітератором по контейнеру з обчисленням дробової частини модуля кожного числа (std::fabs(*it) - std::floor(std::fabs(*it))); якщо значення більше за 0.5, елемент вилучається через it = myList.erase(it), а ітератор безпечно переходить далі.
  Відображення результату: listBox2 очищується та виводить уже відфільтрований список після видалення відповідних елементів. 
## Код
```
private: System::Void button1_Click(System::Object^ sender, System::EventArgs^ e) {
    // Початковий список дійсних чисел
    std::list<double> myList = { 3.2, -3.7, 1.8, 5.4, -0.6, 2.5, 4.9 };

    listBox1->Items->Clear();
    for (double x : myList) {
        listBox1->Items->Add(x.ToString());
    }

    auto it = myList.begin();
    while (it != myList.end()) {
        double absVal = std::fabs(*it);
        double fracPart = absVal - std::floor(absVal);

        if (fracPart > 0.5) {
            it = myList.erase(it); // видаляємо і одразу переходимо на наступний вузол
        }
        else {
            ++it;
        }
    }

    listBox2->Items->Clear();
    for (double x : myList) {
        listBox2->Items->Add(x.ToString());
    }
}
```
<img width="974" height="539" alt="image" src="https://github.com/user-attachments/assets/f0246513-bfdd-49c2-ada9-5ff8a3afef26" />


 
