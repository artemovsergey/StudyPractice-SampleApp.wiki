- создайте папку `Mappers`, которой создайте файл `UserMapper`:

```cs
public static class UserMapper
{
    public static UserDto ToDto(this User user)
    {
        return new UserDto()
        {
            Id = user.Id,
            Login = user.Login,
            Name = user.Name,
            Token = user.Token,
            Avatar = user.Avatar,
            CreatedAt = user.CreatedAt,
            UpdatedAt = user.UpdatedAt
        };
    }

    public static User ToEntity(this UserDto userDto)
    {
        return new User()
        {
            Id = userDto.Id,
            Login = userDto.Login,
            Name = userDto.Name,
            Token = userDto.Token,
            Avatar = userDto.Avatar,
            CreatedAt = userDto.CreatedAt,
            UpdatedAt = userDto.UpdatedAt,
            PasswordHash = null!,
            PasswordSalt = null!,
        };
    }

}
```

**Замечание**: можно воспользоваться библиотекой `AutoMapper` для автоматизации перевода состояния моделей

- теперь для вывода пользователей можно применить оператор `Select`:

```cs
    public ActionResult<List<UserDto>> GetUsers()
    {
        return Ok(_repo.GetUsers().Select(user => user.ToDto()));
    }
```