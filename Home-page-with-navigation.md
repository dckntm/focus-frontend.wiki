
# Navigation
![](https://sun9-51.userapi.com/c857024/v857024479/f39fe/TmFqbkqAPNw.jpg)

## Auth page
path: '/'

way to Report list

## Report list
path: '/reports'

way to 
* Create report
* Organisations
* Report
* Timetables

data that netted from server
```
{
     id: string;
     organization-title: string;
     reports:[{
         id: string;
         report-title: string;
         deadline: boolean;
         }   
     ]
 }
```

## Create report
path: '/create-report'

## Timetables
path: '/timetables'

waited data(array):
```
{
   id: string;
   timetable-title: string;
}

```

way: create timetable

## Report
path: '/report + id'

need the same data as sending from creating report

## Organisations
path: '/organisations'

needed data(array):
```
{
   id: string;
   organization-title:string;
}
```

way to
* Create organizations 
* Organisation settings

## Create organisation
path: '/create-organisation'

## Organisation settings
path: '/organisation-settings + id'

need info about organisation:
```
{
   id:string;
   organization-title:string;
   phone:num;
   adress:string;
}
```
and array of users:
```
{
   id:string;
   username:string;
}
```

way to create user

## Create user
path: '/create-user + id'

