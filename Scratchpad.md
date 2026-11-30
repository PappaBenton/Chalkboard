# Scratchpad

Quick capture for thoughts, questions, and ideas that aren't organized yet.

## New Notes

<!-- Add new notes below this line. -->

## Unsorted Ideas

- 

## Questions to Revisit

- 
`sysmon_indexes` `sysmon` EventCode=1
    (Image="*\\runas.exe" OR OriginalFileName="runas.exe" OR ParentImage="*\\runas.exe"
     OR CommandLine="*/netonly*" OR CommandLine="*-netonly*"
     OR ParentCommandLine="*/netonly*" OR ParentCommandLine="*-netonly*")
| eval User=mvindex(User,-1)
| eval image_name=mvindex(split(lower(Image), "\\"), -1),
       parent_name=mvindex(split(lower(ParentImage), "\\"), -1),
       is_runas=if(image_name="runas.exe" OR lower(OriginalFileName)="runas.exe", 1, 0)

| eval detection_path=case(
    like(lower(CommandLine), "%/netonly%") OR like(lower(CommandLine), "%-netonly%"), "netonly_attempt",
    like(lower(ParentCommandLine), "%/netonly%") OR like(lower(ParentCommandLine), "%-netonly%"), "netonly_executed",
    parent_name="runas.exe", "runas_executed",
    is_runas=1, "runas_attempt")
| where isnotnull(detection_path)

| eval parent_resolution=case(
    ParentImage="-" OR ParentProcessGuid="{00000000-0000-0000-0000-000000000000}", "unresolved",
    ParentUser="-", "user_unknown",
    true(), "resolved")
| eval user_changed=case(
    isnull(ParentUser) OR ParentUser="-", "unknown",
    'ParentUser'!='User', "yes",
    true(), "no")

| rex field=CommandLine "(?i)[/-]user:\"?(?<RunAs_Target>[^\s\"]+)"
| eval RunAs_Target=case(
    isnotnull(RunAs_Target), RunAs_Target,
    like(detection_path, "%_executed"), "see ParentCommandLine",
    like(detection_path, "%_attempt"), "(empty /user)")

| rex field=User "\\\\(?<User_Entity_Value>[^\\\\]+)$"
| eval Host_Entity_Value=host

| rex field=User "(?i)^[^\\\\]+\\\\(?:svc-)?(?<LookupUser>[A-Za-z0-9]+)(?:-(?:admin|azure|da|svradmin|t[0-2]))?$"
| lookup ADUSERS.csv samaccountname AS LookupUser OUTPUT title samaccountname AS user_base_found
| eval title=case(
    isnotnull(title) AND title!="", title,
    isnotnull(user_base_found), "(base found, no title)",
    isnotnull(LookupUser), "(base not in ADUSERS: ".LookupUser.")")

| rex field=RunAs_Target "(?i)^(?:[^\\\\]+\\\\)?(?:svc-)?(?<LookupTarget>[A-Za-z0-9]+)(?:-(?:admin|azure|da|svradmin|t[0-2]))?(?:@.+)?$"
| lookup ADUSERS.csv samaccountname AS LookupTarget OUTPUT title AS target_title samaccountname AS target_base_found
| eval target_title=case(
    isnotnull(target_title) AND target_title!="", target_title,
    isnotnull(target_base_found), "(base found, no title)",
    isnotnull(LookupTarget), "(base not in ADUSERS: ".LookupTarget.")")
| eval target_owner=case(isnull(LookupTarget), null(),
    lower(LookupTarget)=lower(LookupUser), "self_alt_account",
    true(), "other_user")

| fillnull value="-" User title RunAs_Target target_owner target_title
| table _time host detection_path user_changed parent_resolution ParentImage ParentCommandLine ParentUser CommandLine User title RunAs_Target target_owner target_title User_Entity_Value Host_Entity_Value
