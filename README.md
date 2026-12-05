# Fishing Tackle Shop – E-commerce Website

An e-commerce website for selling fishing gear, built with **Java Servlet**, **Hibernate** and **PostgreSQL**. Developed as an academic project by a team of 4, where I was the **team leader**.

## Features

<!-- Keep only what is really implemented -->

**Customer**
- Browse and search products by category
- Product detail page
- Shopping cart
- [Checkout / place order]
- [Register, login, order history]

**Admin**
- [Manage products and categories]
- [Manage orders and customers]

## Tech Stack

| Layer | Technology |
| --- | --- |
| Language | Java [version] |
| Web | Servlet, JSP [/ JSTL] |
| ORM | Hibernate |
| Database | PostgreSQL |
| Server | [Apache Tomcat version] |
| Build tool | [Maven / Gradle] |
| Frontend | [HTML, CSS, JavaScript, Bootstrap] |

## Architecture

[MVC: JSP views → Servlet controllers → Service/DAO layer → Hibernate entities → PostgreSQL.]

```
src/main/java/
├── controller/   # Servlets
├── service/      # Business logic
├── dao/          # Data access with Hibernate
├── model/        # Entities
└── util/         # [HibernateUtil, helpers]
src/main/webapp/  # JSP, CSS, JS, images
```
<!-- Replace with your real structure -->

## Getting Started

### Prerequisites
- JDK [17+]
- Apache Tomcat [10+]
- PostgreSQL 14+
- [Maven]

### Setup

```bash
git clone https://github.com/LeoWestSide/Fishing_Tackle_Shop_Website.git
cd Fishing_Tackle_Shop_Website
```

1. Create a database, e.g. `fishing_shop`.
2. [Import `database.sql` if you have one, or note that Hibernate auto-creates tables (`hbm2ddl.auto`).]
3. Edit the database settings in `[hibernate.cfg.xml]`:

```xml
<property name="hibernate.connection.url">jdbc:postgresql://localhost:5432/fishing_shop</property>
<property name="hibernate.connection.username">YOUR_USER</property>
<property name="hibernate.connection.password">YOUR_PASSWORD</property>
```

4. Build and deploy:

```bash
mvn clean package
# Copy the generated .war to Tomcat's webapps/ folder, then start Tomcat
```

5. Open http://localhost:8080/[context-path]

## Screenshots

| Home | Product list | Cart |
| --- | --- | --- |
| ![Home](docs/home.png) | ![Products](docs/products.png) | ![Cart](docs/cart.png) |

## Team

| Member | Role |
| --- | --- |
| Ngo Tran Ngan Do | Team leader – [your tasks, e.g. architecture, cart, order flow] |
| [Member 2] | [Task] |
| [Member 3] | [Task] |
| [Member 4] | [Task] |

## Roadmap

- [ ] [Online payment integration]
- [ ] [Unit tests]

## Author

**Ngo Tran Ngan Do** – [GitHub](https://github.com/LeoWestSide) · giordianongo2029@gmail.com
