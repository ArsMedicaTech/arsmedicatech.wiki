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

## Appointment

```
(`appointment_no`, `appointment_no`, integer)
(`provider_no`, `provider_no`, integer)
(`appointment_date`, `appointment_date`, date) # YYYY-MM-DD
(`start_time`, `start_time`, time) # HH:MM:SS
(`end_time`, `end_time`, time) # HH:MM:SS
(`name`, `name`, string)
(`demographic_no`, `demographic_no`, integer)
(`reason_code`, `reason_code`, integer)
```

Our model will just match theirs exactly for now, but perhaps with a `created_at` and maybe `updated_at`, since we will allow them to be created on our end - which, yes, makes this model slightly different from the rest.

## Clinic

```
(`clinic_no`, `clinic_no`, integer)
(`clinic_name`, string)
(`clinic_address`, string)
(`clinic_city`, string)
(`clinic_postal`, string)
(`clinic_phone`, string)
(`clinic_fax`, string)
(`clinic_location_code`, integer)
(`clinic_status`, char)
(`clinic_province`, string)
```

In ours, they have the `location` in geojson format in addition.

We will also include a field for `specialty` which will be a string for now.


