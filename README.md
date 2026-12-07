
# Coffee App

<p>
Back-end: Spring boot <br>
Database: MySQL <br>
Font-end: <br> 
<ul>
  <li>Native (Jetpack compose)</li>
</ul>
</p>
Libraries: <br>
Back-end: <br>
<ul>
  <li>O2Auth (security)</li>
  <li>nimbus (JWT handling)</li>
  <li>JPA</li>
  <li>MySQL</li>
  <li>Validation</li>
</ul>

Font-end: <br>
- Native:
  <ul>
    <li>Dagger Hilt (Dependency Injection)</li>
    <li>Navigation Component</li>
    <li> Retrofit</li>
    <li> Coil (Fetch Images)</li>
    <li> Data Store</li>
  </ul>

## Running the back-end

The back-end reads the database password and the JWT signing key from environment variables, so no secrets are stored in the repository.

1. Create the MySQL database `coffee_shop`.
2. In `Back-end/Coffee-Shop`, copy `.env.example` to `.env` and fill in `DB_PASSWORD` and `JWT_SECRET` (at least 32 bytes, e.g. `openssl rand -base64 48`). You can also set them as environment variables instead.
3. Run `./mvnw spring-boot:run`.

Sign In Screen

![Screenshot 2024-08-07 053540](https://github.com/user-attachments/assets/f9e9e0b8-5775-450c-a1e1-da87abc04237)

Sign Up Screen

![Screenshot 2024-08-07 053549](https://github.com/user-attachments/assets/43566c75-5cad-4af3-a1cc-643c98993103)

Home Screen

![Screenshot 2024-08-07 053448](https://github.com/user-attachments/assets/5539ab55-516c-470c-bd79-375441ec9ecd)

Cart Screen

![Screenshot 2024-08-07 053038](https://github.com/user-attachments/assets/c57159fe-3b46-4784-94a9-0e022aa17533)

Order History Screen

![Screenshot 2024-08-07 053010](https://github.com/user-attachments/assets/9b63ee9c-ae67-49dc-a946-320d91a26830)

Product Detail Screen

![Screenshot 2024-08-07 053047](https://github.com/user-attachments/assets/c4fcc9f5-a948-4394-9a30-5c230122f62a)

Checkout Screen

![Screenshot 2024-08-07 053146](https://github.com/user-attachments/assets/ca303a36-3a3c-4520-9fd1-3c90932a0c27)
