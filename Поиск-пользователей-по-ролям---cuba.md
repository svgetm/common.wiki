```
// Поиск юзеров по ролям
private List<User> findUsersBySecRole(String secRoleName) {
        return dataManager.load(User.class)
                .query("select u from sec$User u join u.userRoles ur join ur.role r where r.name = :secRoleName")
                .parameter("secRoleName", secRoleName)
                .list();
    }

// *** Поиск юзеров с системной ролью кубы версии 7.2.Х ***

    private List<User> findAdminsBySecRole(String secRoleName) {
        return dataManager.load(User.class)
                .query("select u from sec$User u join u.userRoles ur where ur.roleName = :roleName")
                .parameter("roleName", secRoleName)
                .list();
    }

```