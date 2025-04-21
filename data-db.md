# 💾 Understanding Data Storage

Divinity supports multiple backends for saving persistent data such as player stats, item tracking, module progress, and more. This page explains your storage options and how to configure them.

---

## 📂 Default Storage: SQLite

By default, Divinity uses a local `data.db` file inside the `/plugins/Divinity/` folder. This is a lightweight SQLite database that requires no setup and works out-of-the-box.

- File-based
- Ideal for small to medium servers
- No external dependencies

---

## 🗄️ Alternative: MySQL

For larger networks or servers with multiple proxies, **MySQL** is recommended. It supports remote syncing and better performance at scale.

To switch to MySQL, update this section in `config.yml`:

```yaml
data:
  auto-save: 15            # Auto-save interval in minutes
  storage:
    type: sqlite           # Change to 'mysql' for MySQL support
    username: none         # Your MySQL username
    password: none         # Your MySQL password
    host: none             # Hostname/IP of your MySQL server
    database: none         # Name of your MySQL database
  purge:
    enabled: false         # Whether to auto-delete old user data
    days: 60               # Days of inactivity before purge
  instant-save: false      # If true, saves changes instantly instead of batching
```

---

## 🧹 Data Purging

You can automatically clean up old data using the `purge` option:

- Set `enabled: true` to turn on automatic purging
- Adjust `days` to control how long inactive users are retained

This helps reduce database size on large servers.

---

## 💡 Tips

- If you're using **MySQL**, make sure your database and user permissions are correctly configured.
- Use `instant-save: true` only if you're not concerned about performance — otherwise, auto-saving is more efficient.
- For backups, simply copy `data.db` or dump your MySQL database.

---

## 🔄 Related Pages

- [[Installation & Setup|Getting-Started]]
- [[engine.yml|engine-yml]]
