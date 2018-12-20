领域服务DomainService类
跨表操作


`public class TaskAppService : ApplicationService, ITaskAppService`
`{`
    `private readonly IRepository<Task, long> _taskRepository;`
    `private readonly IRepository<Person> _personRepository;`
    `private readonly ITaskManager _taskManager;`


     `public TaskAppService(IRepository<Task, long> taskRepository, IRepository<Person> personRepository , ITaskManager taskManager)`
    `{`
        `_taskRepository = taskRepository;`
        `_personRepository = personRepository;`
        `_taskManager = taskManager;`
    `}`

    `public void AssignTaskToPerson(AssignTaskToPersonInput input)`
    `{`
        `var task = _taskRepository.Get(input.TaskId);`
        `var person = _personRepository.Get(input.PersonId);`

        `_taskManager.AssignTaskToPerson(task, person);`
    `}`

   


`}`

----------------------------

    public class TaskManager : DomainService, ITaskManager
{
    public const int MaxActiveTaskCountForAPerson = 3;

    private readonly ITaskRepository _taskRepository;

    public TaskManager(ITaskRepository taskRepository)
    {
        _taskRepository = taskRepository;
    }

    public void AssignTaskToPerson(Task task, Person person)
    {
        if (task.AssignedPersonId == person.Id)
        {
            return;
        }

        if (task.State != TaskState.Active)
        {
            throw new ApplicationException("Can not assign a task to a person when task is not active!");
        }

        if (HasPersonMaximumAssignedTask(person))
        {
            throw new UserFriendlyException(L("MaxPersonTaskLimitMessage", person.Name));
        }

        task.AssignedPersonId = person.Id;
    }

    private bool HasPersonMaximumAssignedTask(Person person)
    {
        var assignedTaskCount = _taskRepository.Count(t => t.State == TaskState.Active && t.AssignedPersonId == person.Id);
        return assignedTaskCount >= MaxActiveTaskCountForAPerson;
    }
}