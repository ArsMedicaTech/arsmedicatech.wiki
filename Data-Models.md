# Data Models and Schema

A note about medical data:

It is protected under very special and strict rules, so I think it would be best if basically only *pull* data from the original EMR, store a `Patient` or `Encounter`, etc, in our system.

So we are basically appending them to be read only fields with perfectly matching naming and data types.

With our own model we can do all kinds of other stuff.

## Encounter

```
('uuid', 'uuid', string)
('note_id', 'note_id', integer)
('demographic_no', 'demographic_no', integer)
('observation_date', 'observation_date', datetime)
('update_date', 'update_date', datetime)
('provider_no', 'provider_no', integer)
('note', 'note', string)
('history', 'history', string)
```

In ours only:
```
('id', RecordID)
('updatedAt', datetime)
('patient_id', RecordID)
('soap_notes', json)
('metadata', json)
```

Note that we technically don't need a `createdAt`, although we theoretically could add one but it would probably make more sense to represent when the entry was first pulled into our system.

`updatedAt` is special though because we won't be updating the EMR data, only our own metadata, etc.

## Patient

```
(`demographic_no`, `demographic_no`, integer)
(`first_name`, `first_name`, string)
(`last_name`, `last_name`, string)
(`province`, `province`, string)
(`postal`, `postal`, string)
(`year_of_birth`, `year_of_birth`, integer)
(`month_of_birth`, `month_of_birth`, integer)
(`date_of_birth`, `date_of_birth`, integer)
(`roster_date`, `roster_date`, date) # Note, not datetime (i.e. `2025-08-13`). It may even be a string.
(`roster_enrolled_to`, `roster_enrolled_to`, integer)
(`patient_status`, `patient_status`, string)
(`patient_status_date`, `patient_status_date`, date) # Same as roster_date.
(`official_language`, `official_language`, string)
(`sex`, `sex`, char)
(`hc_type`, `hc_type`, string)
```

In ours: Actually not much different. Most of our metadata for a patient as a user is in the User collection.
