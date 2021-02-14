## Notificaciones
**ProfileService.cs**

`
public async Task PrepareCollectedData()
        {


            await _backgroundJobManager.EnqueueAsync<UserCollectedDataPrepareJob, UserIdentifier>(
                AbpSession.ToUserIdentifier());
        }
`

## Background Jobs
**UserCollectedDataPrepareJob.cs**
`public class UserCollectedDataPrepareJob : BackgroundJob<UserIdentifier>, ITransientDependency
    `