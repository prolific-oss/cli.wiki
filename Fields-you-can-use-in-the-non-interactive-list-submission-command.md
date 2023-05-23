The fields you can use are:

- ID
- ParticipantID
- StartedAt
- CompletedAt
- IsComplete
- TimeTaken
- Reward
- Status
- StudyCode
- StarAwarded
- BonusPayments
- IP

You can run the command like:

```shell
prolific submission list [study id] --non-interactive --fields="ParticipantID,IsComplete,Status,Reward,IP"
```

or

```shell
prolific submission list [study id] --csv --fields="ParticipantID,IsComplete,Status,Reward,IP"
```