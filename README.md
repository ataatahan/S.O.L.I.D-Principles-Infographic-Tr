# 📘 SOLID Principles in C\#

SOLID, Robert C. Martin (Uncle Bob) tarafından ortaya konmuş ve yazılım geliştirmede **bakımı kolay**, **ölçeklenebilir** ve **temiz kod** yazmayı hedefleyen 5 temel prensipten oluşur.

> 🔑 Amaç: Kodun esnekliğini artırmak, tekrar kullanılabilirliği sağlamak ve değişikliklere karşı dayanıklı hale getirmektir.

---

## 🔹 1. Single Responsibility Principle (SRP)

**"Her sınıfın sadece tek bir sorumluluğu olmalıdır."**

* Bir sınıfın değişmesi için yalnızca **tek bir nedeni** olmalı.
* Aynı sınıfta farklı sorumlulukların toplanması bakımı zorlaştırır.

❌ **Kötü Örnek**

```csharp
public class Report
{
    public void GenerateReport() { /* Rapor oluştur */ }
    public void SaveToFile() { /* Dosyaya kaydet */ }
}
```

✅ **Doğru Örnek**

```csharp
public class ReportGenerator
{
    public void GenerateReport() { /* Rapor oluştur */ }
}

public class ReportSaver
{
    public void SaveToFile() { /* Dosyaya kaydet */ }
}
```

---

## 🔹 2. Open/Closed Principle (OCP)

**"Sınıflar geliştirmeye açık, ancak değiştirmeye kapalı olmalıdır."**

* Yeni özellik eklemek için mevcut kodu değiştirmek yerine, genişletmeliyiz.

❌ **Kötü Örnek**

```csharp
public class Payment
{
    public void Pay(string type)
    {
        if (type == "CreditCard") { /* kredi kartı ile ödeme */ }
        else if (type == "PayPal") { /* paypal ile ödeme */ }
    }
}
```

✅ **Doğru Örnek**

```csharp
public interface IPayment
{
    void Pay();
}

public class CreditCardPayment : IPayment
{
    public void Pay() { /* kredi kartı ile ödeme */ }
}

public class PayPalPayment : IPayment
{
    public void Pay() { /* paypal ile ödeme */ }
}

public class PaymentProcessor
{
    public void Process(IPayment payment)
    {
        payment.Pay();
    }
}
```

---

## 🔹 3. Liskov Substitution Principle (LSP)

**"Türeyen sınıflar, türediği sınıfın yerine sorunsuzca kullanılabilmelidir."**

* Alt sınıflar, üst sınıfların davranışını bozmadan kullanılabilmeli.

❌ **Kötü Örnek**

```csharp
public class Bird
{
    public virtual void Fly() { }
}

public class Penguin : Bird
{
    public override void Fly()
    {
        throw new Exception("Penguenler uçamaz!");
    }
}
```

✅ **Doğru Örnek**

```csharp
public abstract class Bird { }

public class Sparrow : Bird
{
    public void Fly() { /* serçe uçar */ }
}

public class Penguin : Bird
{
    public void Swim() { /* penguen yüzer */ }
}
```

---

## 🔹 4. Interface Segregation Principle (ISP)

**"Kullanılmayan metodları içeren geniş interface’ler oluşturma."**

* Bir interface, sadece ilgili işlevleri içermeli.

❌ **Kötü Örnek**

```csharp
public interface IWorker
{
    void Work();
    void Eat();
}

public class Robot : IWorker
{
    public void Work() { /* çalışır */ }
    public void Eat() { throw new NotImplementedException(); }
}
```

✅ **Doğru Örnek**

```csharp
public interface IWork
{
    void Work();
}

public interface IEat
{
    void Eat();
}

public class Human : IWork, IEat
{
    public void Work() { /* çalışır */ }
    public void Eat() { /* yemek yer */ }
}

public class Robot : IWork
{
    public void Work() { /* çalışır */ }
}
```

---

## 🔹 5. Dependency Inversion Principle (DIP)

**"Yüksek seviye sınıflar, düşük seviye sınıflara bağlı olmamalıdır. Her ikisi de soyutlamalara bağlı olmalıdır."**

* Bağımlılıkları interface üzerinden kurmak gerekir.

❌ **Kötü Örnek**

```csharp
public class FileLogger
{
    public void Log(string message) { /* dosyaya logla */ }
}

public class UserService
{
    private FileLogger logger = new FileLogger();
    public void AddUser(string name)
    {
        logger.Log("User added");
    }
}
```

✅ **Doğru Örnek**

```csharp
public interface ILogger
{
    void Log(string message);
}

public class FileLogger : ILogger
{
    public void Log(string message) { /* dosyaya logla */ }
}

public class DatabaseLogger : ILogger
{
    public void Log(string message) { /* veritabanına logla */ }
}

public class UserService
{
    private readonly ILogger _logger;

    public UserService(ILogger logger)
    {
        _logger = logger;
    }

    public void AddUser(string name)
    {
        _logger.Log("User added");
    }
}
```

---

# 📌 Özet

* **S**ingle Responsibility → Tek sorumluluk.
* **O**pen/Closed → Geliştirmeye açık, değişime kapalı.
* **L**iskov Substitution → Türetilmiş sınıflar, base sınıfı bozmamalı.
* **I**nterface Segregation → Gereksiz metot içermeyen küçük interface’ler.
* **D**ependency Inversion → Bağımlılıkları soyutlamalara dayandır.

---

# 📚 Kaynaklar

* Robert C. Martin – Clean Architecture
* [SOLID Principles by Uncle Bob](https://blog.cleancoder.com/)
* [Microsoft Docs – SOLID](https://learn.microsoft.com/)

---

> ✨ Bu proje, SOLID prensiplerini C# örnekleriyle anlatmak için hazırlanmıştır. Görseller ve UML diyagramlarını `Images/` klasöründe bulabilirsiniz.
