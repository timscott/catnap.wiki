# Introduction

## Features

 * Uses ADO.NET API.  Currently implemented for Sqlite.  Tested with:
   * System.Data.Sqlite
   * Mono.Data.Sqlite
 * Simple fluent mapping
   * Entities
   * Many to one associations (belongs to)
   * One to many associations (collections):
     * Loading - automatically load collections, lazily or eagerly, as specified per collection
     * Cascading - automatically save/update/delete changes to collections, as specified per collection
     * Filtering - selectively load items based on criteria specified per collection
 * Connection and transaction boundaries controlled via a thread safe Unit Of Work context
 * `Repository<T>` base class implements basic persistence operations
 * Simple ICriteria API to build complex find queries
 * Create any kind of parameterized raw SQL query in code
 * Use Linq predicates for queries and to filter collections (very limited at present)
 * Database migration utility
   * Automatically deploy database changes based on migrations that you write (forward only)
   * Very useful for embedded database scenarios
 * Very lightweight (currently about 50k)

## Configuration

Startup might look something like this:

    var sessionFactory = Fluently.Configure
        .ConnectionString("Data source=MyDatabase.sqlite")
        .DatabaseAdapter(DbAdapter.Sqlite)
        .Domain(d =>
        {
            d.IdConvention(x => x.EntityType.Name + "Id")
                .Access(Access.Property)
                .Generator(Generator.GuidComb);
            d.ListParentIdColumnNameConvention(x => x.ParentType.Name + "_id");
            d.BelongsToColumnNameConvention(x => x.PropertyName + "_id");

            d.Entity<Person>(e => {
                e.Property(x => x.FirstName);
                e.Property(x => x.LastName);
                e.Property(x => x.Active);
                e.Property(x => x.MemberSince);
            });
            d.Entity<Forum>(e => {
                e.List(x => x.Posts).ParentIdColumn("PostedTo_id");
                e.Property(x => x.Name);
                e.Property(x => x.TimeOfDayLastUpdated);
            });
            d.Entity<Post>(e => {
                e.Property(x => x.Title);
                e.Property(x => x.Body);
                e.Property(x => x.DatePosted);
                e.BelongsTo(x => x.Poster).Column("Poster_id");
            });
        })
        .Build();

    UnitOfWork.Initialize(sessionFactory);

    using (UnitOfWork.Start())
    {
        DatabaseMigrator.Execute();
    }

Notice that you do not have to map the Id property.  All other persisted properties must be mapped and must have both a getter and a setter.  The getters and setters _do not_ have to be public.  Notice the conventions at the beginning of the domain mapping.  These are not not required if you follow Catnap's default conventions.

### MonoTouch

There are some special considerations for [[using Catnap with MonoTouch|Using-Catnap-With-MonoTouch]].

## Usage

### Get and Save

The following code fetches a forum, changes its title, removes a post and adds a post, then saves the forum.  The Posts collection is loaded lazily.  Adds/deletes to Posts are cascaded when the forum is saved.  At the start of the using block a connection is opened and a transaction started.  At the end of the using block the transaction is committed (or rolled back in the case of an error) and the connection is closed.

    using (UnitOfWork.Start())
    {
       var person = personRepository.Get(1);
       var forum = forumRepository.Get(1);
       forum.Title = "Annoying Complaints";
       forum.RemovePost(forum.Posts[0]);
       forum.AddPost(new Post { Title = "Please help!", Body "Now!", Person = person });
       forumRepository.Save(forum);
    }

### Generic Repository

Catnap includes a base repository implementation that provides the basic persistence operations.  It implements this interface:

    public interface IRepository
    {
        T Get<T>(object id) where T : class, new();
        void Save<T>(T entity) where T : class, new();
        void Delete<T>(object id) where T : class, new();
        IList<T> Find<T>() where T : class, new();
        IList<T> Find<T>(Expression<Func<T, bool>> predicate) where T : class, new();
        IList<T> Find<T>(ICriteria<T> criteria) where T : class, new();
    }

### Criteria

Criteria provides a way to specify conditions for a find command.  For example:

    public class TimeEntryRepository : Repository<TimeEntry>, ITimeEntryRepository
    {
        public IEnumerable<TimeEntry> Find(int projectId)
        {
            return Find(new TimeEntriesCriteria().Project(projectId));
        }

        public IEnumerable<TimeEntry> FindUnbilled(int projectId)
        {
            return Find(new TimeEntriesCriteria().Project(projectId).Billed(false));
        }

        public IEnumerable<TimeEntry> FindBilled(int projectId)
        {
            return Find(new TimeEntriesCriteria().Project(projectId).Billed(true));
        }

        private class TimeEntriesCriteria : Criteria<TimeEntry>
        {
            public TimeEntriesCriteria Project(int projectId)
            {
                return Equal(x => x.Project, projectId);
            }

            public TimeEntriesCriteria Billed(bool billed)
            {
                return Equal(x => x.Billed, billed);
            }

            public TimeEntriesCriteria OlderThan(DateTime date)
            {
                return Less(x => x.Date, date);
            }
        }

The following unit test illustrates more complex criteria:

    public class when_creating_an_complex_condition
    {
        static ICriteria<Person> criteria;
        static IDbCommandSpec target;
        static ISessionFactory sessionFactory;

        Establish context = () =>
        {
            sessionFactory = Fluently.Configure
                .Domain(d =>
                    d.Entity<Person>(e =>
                    {
                        e.Id(x => x.Id).Access(Access.Property);
                        e.Property(x => x.FirstName);
                        e.Property(x => x.LastName);
                        e.Property(x => x.MemberSince);
                    }))
                 .Build();
            criteria = Criteria.For<Person>()
                .Less("Bar", 1000)
                .GreaterOrEqual("Bar", 300)
                .Or(or =>
                {
                    or.NotEqual(x => x.FirstName, "Tim");
                    or.And(and =>
                    {
                        and.Equal("Foo", 25);
                        and.Equal("Baz", 500);
                    });
                })
                .And(and =>
                {
                    and.LessOrEqual(x => x.MemberSince, new DateTime(2000, 1, 1));
                    and.Greater(x => x.MemberSince, new DateTime(1980, 1, 1));
                    and.Where(x => x.LastName == "Scott" || x.LastName == "Jones");
                })
                .Null(x => x.LastName)
                .NotNull("FirstName");
        };

        Because of = () => target = criteria.Build(sessionFactory.New());

        It should_render_correct_sql = () => target.CommandText.Should().Equal(
            "((Bar < @0) and (Bar >= @1) and ((FirstName != @2) or ((Foo = @3) and (Baz = @4))) and ((MemberSince <= @5) and (MemberSince > @6) and ((LastName = @7) or (LastName = @8))) and (LastName is NULL) and (FirstName is not NULL))");

        It should_contain_expected_parameters = () =>
        {
            target.Parameters.Should().Count.Exactly(9);
            target.Parameters.Should().Contain.One(x => x.Name == "@0" && x.Value.Equals(1000));
            target.Parameters.Should().Contain.One(x => x.Name == "@1" && x.Value.Equals(300));
            target.Parameters.Should().Contain.One(x => x.Name == "@2" && x.Value.Equals("Tim"));
            target.Parameters.Should().Contain.One(x => x.Name == "@3" && x.Value.Equals(25));
            target.Parameters.Should().Contain.One(x => x.Name == "@4" && x.Value.Equals(500));
            target.Parameters.Should().Contain.One(x => x.Name == "@5" && x.Value.Equals(new DateTime(2000, 1, 1)));
            target.Parameters.Should().Contain.One(x => x.Name == "@6" && x.Value.Equals(new DateTime(1980, 1, 1)));
            target.Parameters.Should().Contain.One(x => x.Name == "@7" && x.Value.Equals("Scott"));
            target.Parameters.Should().Contain.One(x => x.Name == "@8" && x.Value.Equals("Jones"));
        };
    }

One limitation of the criteria API is that it only provides for conditions on simple properties of the entity.  It does not provide for any aggregate operations on collection or tests against nested properties.

### DbCommandSpec

Where Criteria leaves off, DbCommandSpec picks up.  It allows you to do more complex queries and still return entities instead of raw data.  For example:

    var command = new DbCommandSpec()
        .SetCommandText(
            @"select e.* from TimeEntry e 
                inner join Project p on p.Id = e.ProjectId
                inner join Client c on c.Id = p.ClientId
              where c.Id = @clientId")
        .AddParameter(clientId => id);
    var timeEntries = UnitOfWork.Current.Session.List<TimeEntry>(command);

### ExecuteQuery

In cases where you want to fetch raw data, perhaps to populate DTOs, you can use
ExecuteQuery. For example:

    var command = new DbCommandSpec()
        .SetCommandText(
            @"select e.Id, c.Name from TimeEntry e
                inner join Project p on e.ProjectId = p.Id
                inner join Client c on p.ClientId = c.Id
              where c.Name = @name")
       .AddParameter("@name", "Acme")
    var timeEntries = UnitOfWork.Current.Session.ExecuteQuery(command);

`timeEntries` is an `IEnumerable<IDictionary<string, object>>`, each item of which is a row.  Each item in the dictionary is a key-value pair with Key being the projection name and Value being the value.

### ExecuteNonQuery

    var command = new DbCommandSpec()
        .SetCommandText("create table Foo (Bar varchar(200))");
    UnitOfWork.Current.Session.ExecuteNonQuery(command);

### ExecuteScalar

    var command = new DbCommandSpec()
        .SetCommandText("select count(*) from Foo where Bar = 'bar'");
    int count = UnitOfWork.Current.Session.ExecuteScalar<int>(command);

## Development Priorities

 * Automated tests.  Catnap started as an experimental project that has evolved into something useful.  While it was developed with loose coupling and testability in mind, TDD/BDD was not used.  Getting the code under test will be necessary to allow for fluid change and growth.
   * Unit tests, lots of unit tests.
   * More integration tests.
 * Session cache. Currently there is no caching of fetched entities.  This creates a performance problem for cascading.  To cascade we must retrieve the entire persisted collection in order to synchronize changes.  Therefore, cascading is currently only appropriate for collections of a small size.
 * Lazy loading of BelongsTo (many-to-one) properties.
 * Create adapters for other ADO.NET providers.  This might require some work to the core code to support differences in SQL dialect. 