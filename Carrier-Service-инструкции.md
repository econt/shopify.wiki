## **Carrier Service инструкции**

### **Стъпка 1: Кликнете върху бутона "Setup Carrier Service"**
От началната страница на приложението, можете да достъпите двете опции за добавяне на доставка в уебсайта ви - изберете "Setup Carrier Service".

<img alt="Screenshot 2025-12-17 at 14 13 18" src="https://github.com/user-attachments/assets/310a8c02-9409-4e4d-9d01-d22827ffa42d" />

### **Стъпка 2: Настройте полето за телефонен номер**

1.  Отидете в **Settings → Checkout**.
2.  В секцията **Customer Information**, за полето **Shipping address phone number**, изберете опцията **Required**.
3.  Запазете промените.

<img alt="image" src="https://github.com/user-attachments/assets/e84189a5-3b31-4c9d-a1eb-836fda66a0fe" />

### **Стъпка 3: Активирайте Carrier-Calculated Shipping**

1.  Отидете в **Settings → Shipping and Delivery**.
2.  Активирайте Carrier Accounts
3.  Ако тази опция не е активна, ще трябва да се свържете с поддръжката на Shopify и да поискате ативацията ѝ за вашия план. Можете да следвате инструкциите от [официалното ръководство на Shopify](https://help.shopify.com/en/manual/shipping/setting-up-and-managing-your-shipping/enabling-shipping-carriers).

<img alt="image10" src="https://github.com/user-attachments/assets/7e329dfd-06ee-44d3-bae9-f8a0f09f2cf1" />

### **Стъпка 4: Създайте Carrier Service**

1.  Върнете се в настройките на приложението **Deliver with Econt**.
2.  Натиснете бутона **Create Carrier Service**, за да финализирате интеграцията.

<img alt="image2" src="https://github.com/user-attachments/assets/d5354030-b593-4b5f-baa6-71c9f7a89171" />

<img alt="image2" src="https://github.com/user-attachments/assets/63e2b754-72f1-4ac0-90c9-e0810eef44dc" />


### **Стъпка 5: Добавете Еконт като Shipping Rate Provider**

1.  Отидете в настройките на Shopify магазина - **Settings > Shipping and delivery > General shipping rates** (или друг профил)
2.  В Shipping zones натиснете на бутона **Add Rate**
3.  Изберете от Rate type опцията **Use carrier or app to calculate shipping rates**
4.  Под него изберете **Econt Shipping Rate Provider**
5.  Натиснете бутона **Done**

<img width="646" height="509" alt="Screenshot 2025-10-10 at 20 53 31" src="https://github.com/user-attachments/assets/51360ff6-adca-4fe7-982b-b69a7e056392" />

След това ще видите, че shipping rate-а е добавен:

<img width="722" height="174" alt="Screenshot 2025-10-10 at 20 53 50" src="https://github.com/user-attachments/assets/d325dbcd-18e3-4856-9390-407917a355b3" />

### **Стъпка 6: Изберете вида доставка, която да се показва на клиента**

1. Отидете в настройките на приложението - **Apps > Deliver with Econt > Settings**
2. Изберете дали да бъде само до адрес, само до офис или еконтомат или и двете опции заедно.
3. Запазете промените.

<img alt="image4" src="https://github.com/user-attachments/assets/9fdd0461-967e-42ab-b7ae-bd7b37aaf660" />


### **Стъпка 7: Проверете финалните настройки в Econt Delivery**

За да сте сигурни, че всичко работи коректно, направете финална проверка на настройките в профила си в Еконт.

1.  Влезте отново в **[Econt Delivery](https://delivery.econt.com/)** и изберете вашия магазин.
2.  **Проверете секция "Изпрати от" (Send From):** Уверете се, че сте посочили коректни данни за подател (адрес, офис или Еконтомат).
3.  **Проверете секция "Плащане" (Payment):** Конфигурирайте методите за плащане, които ще предлагате, като например "Наложен платеж" или "Фиксирана цена" за различните видове доставки.

### Когато сте готови, ще виждате това на началния си екран:
<img alt="image5" src="https://github.com/user-attachments/assets/5fb749b1-7de1-4caf-89d1-e1ce7d787370" />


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