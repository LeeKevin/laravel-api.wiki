Entities, Repositories, and Value Objects represent a core part of the Model layer. This layer interfaces with storage to retrieve, persist, and process data.

1. [Entities](#entities)
2. [Repositories](#repositories)
3. [Value Objects](#valueobjects)
4. [Putting them together](#alltogethernow)

### Entities <a name="entities"></a>

Entities extend `App\Domain\Object` and implement `App\Domain\Entities\Entity`

```
namespace App\Domain\Entities;

use App\Domain\Object;
use App\Infrastructure\Doctrine\DoctrineEntity;

class Task extends Object implements Entity
{

    use DoctrineEntity;
...
```

The implementation for the `Entity` interface (in this example, `DoctrineEntity`) can be swapped out based on your ORM. This project currently only supports Doctrine, however.



####Validation

Validation on the entities' attributes uses Laravel's built-in validation. 
You must first declare a `rules` function on your entity that returns a set of [validation rules](https://laravel.com/docs/5.1/validation#available-validation-rules). The implementation of the `unique` and `exists` validation rules can be found [here](http://www.laraveldoctrine.org/docs/1.0/orm/validation).
```
    /**
     * Validation rules for the User entity
     *
     * @return array
     */
    protected function rules() {
        return [
            'email'     => 'required|email|unique:' . get_class($this),
            'password'  => 'required',
            'firstname' => 'required|alpha_dash',
            'lastname'  => 'required|alpha_dash'
        ];
    }
```

To validate an entity, call `validate` on the entity and pass in an associative array of attributes to check for validity.

```
$user->validate($attributes);
```

Alternatively, to retrieve the result of the last validation, you may call `valid` on the entity:

```
if ($user->valid()) {
    ...
}
```

If you are using entities that use the trait `DoctrineEntity`, the entities will be automatically validated when they are created or filled with attributes:
```
\App\Domain\Entities\User::create($attributes);

// or

\App\Domain\Entities\User::fill($attributes);
```

####Accessors and Mutators

These accessors and mutators resemble those on Laravel's Eloquent models.

#####Defining An Accessor
     
To define an accessor, create a getFooAttribute method on your entity where Foo is the "camel" cased name of the column you wish to access. In this example, we'll define an accessor for the `first_name` attribute. The accessor will automatically be called when attempting to retrieve the value of `first_name`:
```
    /**
     * Get the user's first name.
     *
     * @param  string  $value
     * @return string
     */
    public function getFirstNameAttribute($value)
    {
        return ucfirst($value);
    }
```

As you can see, the original value of the column is passed to the accessor, allowing you to manipulate and return the value. To access the value of the mutator, you may simply access the `first_name` attribute:
```
$firstName = $user->first_name;
```

#####Defining A Mutator

To define a mutator, define a setFooAttribute method on your entity where Foo is the "camel" cased name of the column you wish to access. So, again, let's define a mutator for the `first_name` attribute. This mutator will be automatically called when we attempt to set the value of the `first_name` attribute on the entity:

```
    /**
     * Set the user's first name.
     *
     * @param  string  $value
     * @return string
     */
    public function setFirstNameAttribute($value)
    {
        $this->first_name = strtolower($value);
    }
```

The mutator will receive the value that is being set on the attribute, allowing you to manipulate the value and set the manipulated value for the entity. For example, if we set the `first_name` attribute for a User entity:

```
$user->first_name = 'Bob';
```

In this example, the `setFirstNameAttribute` function will be called with the value "Bob". The mutator will then apply the `strtolower` function to the name and set its value on the entity.



### Repositories <a name="repositories"></a>

### Value Objects <a name="valueobjects"></a>

Value Objects are immutable groupings of attributes that are not based on identity (i.e. an `id`) and are assigned to an Entity.

Value Objects also extend `App\Domain\Object`. For our pre-built `Users` entity, we have a `Name` value object:

```
namespace App\Domain\ValueObjects;

use App\Domain\Object;
class Name extends Object
{
    protected $firstname;
    protected $lastname;

    public static function create($firstname, $lastname)
    {
        $name = new self();
        $name->firstname = $firstname;
        $name->lastname = $lastname;

        return $name;
    }

    protected function rules() 
    {
        return [
            'firstname' => 'required|alpha_dash',
            'lastname'  => 'required|alpha_dash',
        ];
    }
}

...

class Users extends Object implements Entity 
{
...
    /*
     *
     * @var App\Domain\ValueObjects\Name
     */
    protected $name;
...
```

Validation, accessors, and mutators work the same on value objects as on entities.

If you are using entities that use the trait `DoctrineEntity`, the entities' embedded value objects will be automatically have their attributes set and validated when one of their attribute names are passed in the `Entity::create` or `Entity::fill` methods:
```
$user = \App\Domain\Entities\User::fill([
    'email' => 'bob@test.com',
    'password' => 'password',
    'firstname' => 'Bob',
    'lastname' => 'Johnson'
]);

echo $user->name->firstname . " " . $user->name->lastname; //Returns "Bob Johnson"
```

### Putting them together <a name="alltogethernow"></a>