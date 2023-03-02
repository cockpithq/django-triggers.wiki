`django-triggers` is intended for implementing event driven business logic configurable through Django admin site.

Let's say we have a `Task` model represents of an item of to-do list:

```python
from django.contrib.auth.models import User


class Task(models.Model):
    done = Signal()
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    is_done = models BooleanField()
    
    def mark_as_done():
        if not self.is_done:
            self.is_done = True
            self.save()
            self.done.send(sender=self.__class__, task=self)
```

We need to send to the user some information about the tasks when all of them are done. With `django-triggers`, it can be solved in the following way:

```python
from django.db import transaction
from django.dispatch import receiver
from django.template import Template, Context

from triggers.models import Action, Condition, Event

from my_app.models import Task


class TaskDoneEvent(Event):
    pass


@receiver(Task.done)
def on_task_done(sender, **kwargs):
    for event TaskDoneEvent.objects.all():
        transaction.on_commit(event.fire_single(self.user_id))


class HasUndoneTaskCondition(Condition):
    value = models.BooleanField()

    def is_satisfied(self, user) -> bool:
        return Tasks.objects.filter(user=user, is_done=False).exists()

class SendEmailAction(Action):
    message = models.Text()

    def perform(self, user, context):
        context['tasks'] = Tasks.objects(user=user).all()
        message_template = Template(self.message)
        user.email_user('Your TODO list', message_template.render(Context(context)))
```

Events, conditions and actions automatically appears on the admin site after applying Django migrations.