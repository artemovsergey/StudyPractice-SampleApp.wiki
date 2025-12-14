# Модель Relation

- в папке `Entities` создайте класс модели `Relations`:

```csharp
public class Relation : Base
{
    public User? Followed { get; set; }
    public int FollowedId { get; set; }

    public User? Follower { get; set; }
    public int FollowerId { get; set; }

    public Relation(int followerId, int followedId)
    {
        FollowedId = followedId;
        FollowerId = followerId;

        if (FollowedId == FollowerId)
            throw new Exception("Пользователь не может быть подписан сам на себя");
    }
}
```

- в `SampleAppContext` создайте коллекцию `public DbSet<Relation> Relations {get; set;}`

- создайте миграцию
- выполните миграцию

<img alt="image" src="https://github.com/user-attachments/assets/349b756e-9c5d-4d1a-9498-51f4304b42a0" />

# Конфигурация таблицы Relation

- в класс `User` добавьте навигационные свойства:

```csharp
public IEnumerable<Relation>? FollowedRelations { get; set; }
public IEnumerable<Relation>? FollowerRelations { get; set; }
```
- в классе `SampleAppContext` в метод `OnModelCreating` добавьте конфигурацию для `Relation`:

```csharp
modelBuilder.Entity<Relation>(entity =>
        {
            entity.HasKey(e => e.Id);

            // Внешний ключ для Followed (пользователь, на которого подписываются)
            entity
                .HasOne(e => e.Followed)
                .WithMany(u => u.FollowedRelations)
                .HasForeignKey(e => e.FollowedId)
                .OnDelete(DeleteBehavior.Restrict);

            // Внешний ключ для Follower (пользователь, который подписывается)
            entity
                .HasOne(e => e.Follower)
                .WithMany(u => u.FollowerRelations)
                .HasForeignKey(e => e.FollowerId)
                .OnDelete(DeleteBehavior.Restrict);

            entity.HasIndex(e => new { e.FollowerId, e.FollowedId }).IsUnique();

            //Check constraint
            entity.ToTable(t =>
                t.HasCheckConstraint("CK_Relation_SelfFollow", "\"FollowedId\" != \"FollowerId\"")
            );

            // entity.HasCheckConstraint("CK_Relation_SelfFollow", "FollowedId != FollowerId");

            entity.HasIndex(e => e.FollowerId);
            entity.HasIndex(e => e.FollowedId);
        });
```

# Создание ограничений на уровне базы данных Postgres

- ограничение можно сделать в конфигурации

```csharp
//Check constraint
entity.ToTable(t =>
   t.HasCheckConstraint("CK_Relation_SelfFollow", "\"FollowedId\" != \"FollowerId\"")
);
```

<img alt="image" src="https://github.com/user-attachments/assets/36fb2abd-fe87-404b-9ddb-bbff3127f8d5" />



