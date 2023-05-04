# Dokumentacja do języka Rust

## cargo doc
Komenda wbudowana w narzędzie cargo, po wywołaniu `cargo doc` automatyczne generuje dokumentacje do folderu `target/docs` na podstawie dokumentacji zawartej w kodzie. Istnieje też serwis docs.rs, na którym znajdziemy dokumentacje do wszystkich bibliotek dostępnych na serwisie cargo.

### Sposób działania:
![image](https://user-images.githubusercontent.com/127388595/236200030-3a9b33db-2e49-43d2-aace-cd3db03fb4b5.png)
![image](https://user-images.githubusercontent.com/127388595/236199946-1b33565f-0779-49f2-ba21-d73409cbfdde.png)

### Przykłady:
* https://doc.rust-lang.org/std/option/enum.Option.html
* https://docs.rs/random/

## mdBook
Zrobiony przez twórców języka rust jako zastępca GitBooka. Używany do dokumentacji pisanej ręcznie, opisywania działania programów i do instrukcji. Dokumentacja jest pisana za pomocą markdowna. Konfiguruje się w pliku `book.toml` i po wywołaniu `mdbook build` dostaniemy folder z plikami które możemy umieścić na zwykłym statycznym hostingu.

### Sposób działania:
![image](https://user-images.githubusercontent.com/127388595/236202586-9bb83c07-1ca8-4798-b932-9844f4dee0d4.png)
![image](https://user-images.githubusercontent.com/127388595/236202283-47bc4075-ffb9-4543-885a-fa647887a368.png)


### Przykłady:
* https://docs.ankiweb.net/
* https://doc.rust-lang.org/nomicon/

# Dokumentacja do języka Kotlin
## KDoc
Narzędzie do generowania dokumentacji dla języka Kotlin, które pozwala na pisanie dokumentacji w stylu JavaDoc. KDoc generuje dokumentację w formacie HTML. Razem z narzędziem dokka, pozwala na generowanie dokumentacji nawet dla projektów które mieszają kotlin z javą.

### Sposób działania:
![image](https://user-images.githubusercontent.com/127388595/236203974-be21b038-e643-4078-a280-65f0bbe96800.png)
![image](https://user-images.githubusercontent.com/127388595/236204051-c4d494fe-782e-4a3a-8e2a-c051002eddd2.png)

### Przykłady:
* https://kotlinlang.org/api/kotlinx.coroutines/
* https://hexagonkt.com/api/index.html
