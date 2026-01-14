## **Carrier Service инструкции**

### **Стъпка 1: Кликнете върху бутона "Setup Carrier Service"**
От началната страница на приложението, можете да достъпите двете опции за добавяне на доставка в уебсайта ви - изберете "Setup Carrier Service".

<img width="1271" height="1010" alt="carrier-service-1" src="https://github.com/user-attachments/assets/f2dd9a20-87ce-4e1a-b191-10029e7a5424" />

### **Стъпка 2: Настройте полето за телефонен номер**

1.  Отидете в **Settings → Checkout**.
2.  В секцията **Customer Information**, за полето **Shipping address phone number**, изберете опцията **Required**.
3.  Запазете промените.

<img width="2378" height="1600" alt="carrier-service-2" src="https://github.com/user-attachments/assets/1b275da2-7f12-4b30-b904-824208bedb37" />

### **Стъпка 3: Активирайте Carrier-Calculated Shipping**

1.  Отидете в **Settings → Shipping and Delivery**.
2.  Активирайте Carrier Accounts
3.  Ако тази опция не е активна, ще трябва да се свържете с поддръжката на Shopify и да поискате ативацията ѝ за вашия план. Можете да следвате инструкциите от [официалното ръководство на Shopify](https://help.shopify.com/en/manual/shipping/setting-up-and-managing-your-shipping/enabling-shipping-carriers).

<img width="2380" height="1602" alt="carrier-service-3" src="https://github.com/user-attachments/assets/23752c6a-d5a6-4e0f-99ae-165adb4784c3" />

### **Стъпка 4: Създайте Carrier Service**

1.  Върнете се в настройките на приложението **Deliver with Econt**.
2.  Натиснете бутона **Create Carrier Service**, за да финализирате интеграцията.

<img width="1272" height="1010" alt="carrier-service-4" src="https://github.com/user-attachments/assets/8a3f3455-0230-42e2-a564-2ab8d7402e00" />
<img width="1271" height="1012" alt="carrier-service-4-1" src="https://github.com/user-attachments/assets/386ea66f-3523-4027-a4cf-c9570da337fd" />

### **Стъпка 5: Добавете Еконт като Shipping Rate Provider**

1.  Отидете в настройките на Shopify магазина - **Settings > Shipping and delivery > General shipping rates** (или друг профил)
2.  В Shipping zones натиснете на бутона **Add Rate**
3.  Изберете от Rate type опцията **Use carrier or app to calculate shipping rates**
4.  Под него изберете **Econt Shipping Rate Provider**
5.  Натиснете бутона **Done**

<img width="646" height="509" alt="Screenshot 2025-10-10 at 20 53 31" src="https://github.com/user-attachments/assets/51360ff6-adca-4fe7-982b-b69a7e056392" />

След това ще видите, че shipping rate-а е добавен:

<img width="722" height="174" alt="carrier-service-5" src="https://github.com/user-attachments/assets/50967711-6542-4f4a-af87-6a9e66a85aee" />

### **Стъпка 6: Изберете вида доставка, която да се показва на клиента**

1. Отидете в настройките на приложението - **Apps > Deliver with Econt > Settings**
2. Изберете дали да бъде само до адрес, само до офис или еконтомат или и двете опции заедно.
3. Запазете промените.

<img width="1269" height="1010" alt="carrier-service-6" src="https://github.com/user-attachments/assets/b5f4bd70-6e7d-4a70-845c-154a76eb126e" />

### **Стъпка 7: Проверете финалните настройки в Econt Delivery**

За да сте сигурни, че всичко работи коректно, направете финална проверка на настройките в профила си в Еконт.

1.  Влезте отново в **[Econt Delivery](https://delivery.econt.com/)** и изберете вашия магазин.
2.  **Проверете секция "Изпрати от" (Send From):** Уверете се, че сте посочили коректни данни за подател (адрес, офис или Еконтомат).
3.  **Проверете секция "Плащане" (Payment):** Конфигурирайте методите за плащане, които ще предлагате, като например "Наложен платеж" или "Фиксирана цена" за различните видове доставки.

### Когато сте готови, ще виждате това на началния си екран:
<img width="1270" height="1010" alt="carrier-service-7" src="https://github.com/user-attachments/assets/e922a6e7-7b85-42e9-ab5e-d35bfbe025c6" />

### 🧾 Проверка на интеграцията – Уверете се, че всичко работи правилно

1.  Отворете вашия онлайн магазин като клиент.
2.  Добавете произволен продукт в количката.
3.  Продължете към Checkout (Плащане).
4.  Попълнете примерни клиентски данни:
    - Име и фамилия
    - Адрес и пощенски код
    - Телефонен номер (задължителен)
      
След като въведете адрес, в секцията Shipping method (Метод на доставка) трябва да видите автоматично заредени опции от Econt
<img alt="image6" src="https://github.com/user-attachments/assets/01bc63d9-d957-4b1f-8587-d56b1620bf00" />