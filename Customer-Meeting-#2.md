    Date: 30.10.2020
    Time: 10.30 - 11.00
    Platform: Google Meet
    Note taker: Özgürcan Öztaş

Attendees
- []  Yasin Kaya
- []  Göksu Başer
- []  Burak Berk Özer
- []  Onur Enginer
- []  Afra Arslan
- []  Nursima Çelik
- []  Öncel Keleş
- []  Muhammet Tayyip Yazıcı
- [x]  Özgürcan Öztaş
- []  Ahmet Yiğit Gedik
- []  Kaan Durak
- []  Nazım Berke Metin


# Agenda

1. Asking several questions regarding the project and its requirements

# Meeting Notes

1. Questions are answered as below:
- Should payment be real or dummy? (1.1.8)
+ Payments are planned as dummy transactions.
- Is EFT necessary? Which payment methods must be implemented? (1.1.8)
+ Credit/Debit card is a must for payment and features of MasterCard, Visa and American Express are must for payment method. EFT is a nice to have.
- Should we implement a recommendation system or can we use an existing library? (1.1.11)
+ It's a design choice, both of the two approach are acceptable.
- Should the guests be able to comment on a product they bought? (1.2.5.2)
+ Yes, it can be implemented as a different page for guests.
- How much Google Maps integration is needed? (1.2.8)
+ Complete integration is requested and requiring a complete direction from users' current location should be provided accurately.
- How should the recommendation system work? Based on search or purchase history? (1.2.9)
+ It is a merge of both histories, with a percentage recommended as 50% each.
- How should we store payments information?
+ Since the payment is planned as dummy transactions, the credit cards should have mock numbers thus storing them without hashing for educational purposes are legit and it is stated in GDPR.
