use("shop");
 db.products.insertOne
([{ name: "apple juice", price: 3.5,  category: "drinks" }]);

 db.products.insertMany (
 [{ name: "Cabbage", price: 1.5, category: "vegetables"},
{name: "bear", price: 4.5, category: "toy" },
 {name: "Fatum", price: 150.0, category: "parfume"},
{name: "Sprite", price: 2.0, category: "drinks"}]);

 2. Получите список всех товаров, хранящихся в коллекции `products`  
 db.products.find();

## 3. Добавление одного документа
 Добавьте в коллекцию **`products`** один товар, содержащий название, цену и категорию.  
 db.products.insertOne({
 name: "book",
  price: 5.8,
  category: "thriller"
 });

 ### 4. Добавление нескольких документов
Добавьте в коллекцию **`products`** несколько товаров одновременно, каждый из которых содержит название, цену и категорию.  
 db.products.insertMany (
 [{ name: "cake", price: 15, category: "pastry"},
 {name: "cake", price: 14.5, category: "pastry"},
 {name: "Kirke", price: 120.0, category: "parfume"}]
 );

 ### 5. Вывод всех товаров
 Получите список всех товаров, хранящихся в коллекции **`products`**.  
 db.products.find();

 ### 6. Поиск товара по названию
 Найдите товар в коллекции **`products`**, у которого название **"bear"**.  
 db.products.find({name: "bear"});

 ### 7. Фильтрация товаров по цене
 Найдите все товары, у которых цена больше **60**.  
 db.products.find({price: {$gt: 60}});

 ### 8. Обновление данных товара
Измените цену товара с названием **"Laptop"** на новое значение **1300**. 
 *сначала добавлен Laptop, так как его не было в коллекции)
 db.products.insertOne
 ([{name: "Laptop", price: 1500, category: "technic"}]);

db.products.updateOne(
  {name: "Laptop"},     
 {$set: {price: 1300}}      
);

 ### 9. Удаление одного товара
 Удалите товар с названием **"Sprite"** из коллекции **`products`**.  
 db.products.deleteOne({name: "Sprite"});

### 10. Удаление товаров по условию
 Удалите все товары, у которых цена меньше **4**.  
  db.products.deleteMany({price: {$lt: 4}});

  ### 11. Создание индекса.
   Создайте индекс для поля `name`, чтобы ускорить поиск товаров по названию.  
 db.products.createIndex ({name: 1});

 ### 12. Подсчет количества товаров.
  Определите, сколько товаров содержится в коллекции **`products`**.  
 db.products.countDocuments();

### 13. Поиск товаров в ценовом диапазоне.
 Найдите все товары, цена которых находится в диапазоне от **100 до 1000**.  
 db.products.find({ price: {$gte: 100, $lte: 1000}});

 ### 14. Фильтрация по категории. Найдите все товары, которые принадлежат категории **"cake"**.  
db.products.find({category: "pastry"});

### 15. Добавление нового поля ко всем товарам. Добавьте в каждый товар новое поле **`stock`**, которое будет содержать значение **50**.  
 db.products.updateMany({}, {$set: {stock: 50}});

## 16. Добавление товара с вложенным документом. Добавьте новый товар в коллекцию **products**, в котором будет поле **details**, содержащее вложенные данные о бренде и модели товара. 
db.products.insertOne({
name: "Laptop",
 price: 1200,
  category: "technic",
 details: {
   brand: "Apple",
   model: "Pro 16"
}});

## 17. Поиск товаров с определенным полем Найдите все товары, у которых присутствует поле **details**.
db.products.find({ details: { $exists: true } });
## 18. Массовое обновление цен Увеличьте цену всех товаров в коллекции **products** на **10%**.
db.products.updateMany(
 {}, { $mul: { price: 1.1 } } );

## 19. Добавление массива в товары Добавьте в каждый товар новое поле **reviews**, которое будет массивом, содержащим первый отзыв с именем пользователя и его оценкой
db.products.updateMany( {}, { $set: { reviews: [{
    user: "Peter Pen",
    rating: 5,
   comment: " Exellent quality!"
 } ]}})

 ## 20. Добавление нового отзыва в массив у товара “Laptop” - добавим ещё один отзыв, но только в товар "Laptop":
db.products.updateOne(
 { name: "bear" },
 { $push: {
  reviews: {
 user: "Helen",
 rating: 5,
  comment: "My child really likes it"
 } }  } )

## 21. Поиск товаров, где есть отзыв с рейтингом 5
db.products.find({ "reviews.rating": 5 })

db.products.updateOne  // убрала ошибочно задвоенное поле в "apple juice"
 ({ price: 0 },
  { $unset: { price: "" } })

  ## 22. Удаление вложенных данных Удалите все отзывы у товара **"Laptop"**, но сам товар должен остаться в коллекции. 
db.products.updateOne(
  { name: "Laptop" },
  { $unset: { reviews: "" } } )


  ## 23. Создание новой коллекции и добавление данных. Создайте коллекцию **`orders`** и добавьте в нее заказ, 
 содержащий информацию о пользователе, список товаров, общую сумму и статус заказа.
 db.orders.insertOne({
  user: {name: "Anna Gold", email: "anna@mail.com" },
  products: [{ name: "Laptop", price: 1320 }, { name: "Cake", price: 16.5 }],
 total: 1336.5,
  status: "waiting for payment" })

  db.orders.insertMany([
  { user: { name: "Inna Fox",  email: "inna@mail.com" },
    products: [ { name: "Laptop", price: 1320 },{ name: "Fatum", price: 165 }],
    total: 1485,
  status: "Shipped" },
 
    { user: { name: "Georg Troman",  email: "georg@mail.com"},
    products: [{ name: "cake", price: 16.5 }, { name: "Phone", price: 500 }],
   total: 516.5,
   status: "Pending" },
 
  { user: {name: "Maria", email: "maria@mail.com"},
   products: [{ name: "Phone", price: 850 }, { name: "bear", price: 4.95 } ],
    total: 854.95,
   status: "Pending"},

 { user: { name: "Peter Pen",  email: "peter@mail.com"},
   products: [{ name: "cake", price: 16.5 }, { name: "Kirke", price: 132}],
    total: 148.5,
   status: "Pending" }, ])

  ## 24.  Обновите статус заказа с **"Pending"** на **"Shipped"**.
db.orders.updateMany(
{ status: "Pending" },
 { $set: { status: "Shipped" } })

   ## 25. Подсчет заказов по статусу Определите, сколько заказов имеют статус "Shipped". 
 db.orders.countDocuments({ status: "Shipped" })
 или: db.orders.aggregate([
  { $match: { status: "Shipped" } },   
{ $count: "totalShipped" } ])
 
  ## 26. Удалите все заказы, в которых содержится товар "Phone". 
  db.orders.deleteMany({ "products.name": "Phone" })
 
  ## 27. Создание связи между заказами и пользователями
  Добавьте в коллекцию `users` информацию о пользователе, а затем обновите заказы, чтобы они содержали 
 ссылку на идентификатор пользователя. 
  db.users.insertMany ([
  { name: "Inna Fox", 
    email: "inna@mail.com",    
   address: "Paris,  France"},
   {
     name: "Georg Troman",
    email: "georg@mail.com",
    address: "Nurenberg, Germany" },
  {
    name: "Maria", 
    email: "maria@mail.com",
    address: "Rome, Italy" },
  {
   name: "Peter Pen", 
   email: "peter@mail.com", 
   address: "Leipzig, Germany" }])

db.users.insertOne({
  name: "Anna Gold",
  email: "anna@mail.com",
  address: "Berlin, Germany"
});

 db.orders.bulkWrite([
 {   updateOne: {
    filter: { "user.name": "Inna Fox" },
      update: { $set: { userId: ObjectId("68faa36a125667c2c1282f41") } }
   }},
  {  updateOne: {
    filter: { "user.name": "Peter Pen" },
     update: { $set: { userId: ObjectId("68faa36a125667c2c1282f44") } }
    } },
  {   updateOne: {
    filter: { "user.name": "Anna Gold" },
     update: { $set: { userId: ObjectId"6903f3f9028e6c91c08184d5") } }
   } }]);

   ## 28. Объединение данных из двух коллекций. Выполните агрегирование, чтобы вывести все заказы вместе 
  с информацией о пользователях, оформивших их. 
 db.orders.aggregate([
 {   $lookup: {
      from: "users",            
      localField: "userId",    
      foreignField: "_id",      
      as: "user_info"          
    }},
  {    $unwind: "$user_info"      
  },
  }
    $project: {                 
      _id: 0,
     "user_info.name": 1,
     "user_info.email": 1,
     "user_info.address": 1,
     products: 1,
     total: 1,
     status: 1
  } } ]) .pretty() ;

  ## 29.  Найдите все товары, у которых цена больше 1000, отсортируйте их по убыванию цены. 
  db.products.find({ price: { $gt: 1000 } }).sort({ price: -1 });


  ## 30. Создание уникального индекса В коллекции `customers` создайте индекс на поле `email`, который обеспечит уникальность этого поля, чтобы предотвратить дублирование записей.

  db.customers.insertMany([
  { name: "Inna Kors", email: "kors@mail.com" },
  { name: "Georg Green", email: "green@mail.com" },
  { name: "Maria Mirabella", email: "mirabella@mail.com" },
  { name: "Peter Forster", email: "forster@mail.com" }]);

 db.customers.createIndex({ email: 1 }, { unique: true })
 db.customers.getIndexes();