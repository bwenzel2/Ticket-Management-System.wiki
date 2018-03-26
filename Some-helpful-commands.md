# Motivation for this post
While messing with the system and figuring out how it works, I find myself scavenging the slack channel for the snippets of code to help things propagate throughout the system. So I thought it would be helpful to make a page for the commands that are necessary right now for the development process. So without further adieu, here's a list of a few that I searched for (feel free to add more).

### Creating a Ticket
1. `python manage.py shell`
1. `from TicketMaster.models import Ticket`
1. `t = Ticket(description='My sample description').save()`

### Make a Login Account
1. `python manage.py createsuperuser`

### Migrating and Why
1. `python manage.py makemigrations`
1. `python manage.py migrate`

The commands above are the basic commands in order to propagate any changes made to work with the system.

[Migration](https://docs.djangoproject.com/en/2.0/topics/migrations/) - whenever changes are made to any of the models setup in our project, it is necessary to migrate the changes in order to function with the database.

[Models](https://docs.djangoproject.com/en/2.0/topics/db/models/) - They are basically what is to be stored in the designated database; in our case, we are storing tickets with various parameters that include the status, creator, date, and a description.

### The "OperationalError at / no such table: TicketMaster_ticket" Fix
This is a problem that'll probably come up if you try to run the current repository on 3/17/2018. Basically, we are missing a migration folder in the TicketMaster app. From my understanding, we need to do some django magic and it will write the necessary SQL code to properly store our information in the database. Normally, we can do `python manage.py makemigrations`. However, it's not detecting any changes since we haven't necessarily made any changes. We need to explicitly call the app to make the migrations in order for it to function properly.

1. `python manage.py makemigrations TicketMaster`
2. `python manage.py migrate --fake-initial`

After that, you should be set! 

### Deleting Tickets
1. `python manage.py shell`
1. `from TicketMaster.models import Ticket`
1. `Ticket.objects.filter(id=<Ticket ID number>).delete()`