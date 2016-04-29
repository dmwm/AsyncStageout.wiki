```python

#=======================================================

# THE DAG NODE

def TheDAG_Node() :
  Execute(PreJob)     # possibly effectively incorporates a delay for HC
 
  Submit (HTCondor Job)  # on the vanilla pool aka grid

  Execute (PostJob)

  if PostJobExitCode == 1:
      #Go Back To The Beginning. Max retry is 3
      pass #for syntax highlighting
  elif PostJobExitCode == 4:
      #DEFER the postjob, i.e.: re-execute it in 30 minutes
      pass
  else:
      Terminate()

def PostJob():

    if HTCondorJob == OK:
        ProcessStageOut()
        #putting the filemetadata in oracle is the very last thing since
        #we want the publication to start only when the job is finished successfully
        if ProcessStageOut() == OK:
            try:
                UploadMetaDataInOracle (ntry = 3 ?)
            except:
                Retry() #run a new job somewhere else up to 2 times
        else:
            Retry()
    else:
        Retry()



def ProcessStageOut():
    if JobWrapperOnWorkerNodeFailedToPutDocInCouchDB:
        try:
            PutDocumentInCounchDB (status=NEW) #nretry configured in ASO
        except:
            exit(4) #4 means we retry the postjob in 30 minutes, hence we retry to put the document in couch

    while DocumentStatusInCouchDB == NEW or AQUIRED:
        #Sleep and PollCouch
        pass

    if DocumentStatusInCouchDB == DONE:
        ExitCode = 0
        return OK

    if DocumentStatusInCouchDB == FAILED:
        if FailReason == TimeOut:
            #Nothing special is done. It's a simple recoverable error
            pass
        Retry()


def Retry():
    RetryCount += 1
    if RetryCount < 3:
        ExitCode = 1 # will make DAG retry the node
    else:
        ExitCode = 0 # will end DAG node
    ExitFromPostJob

==============================================================

# THE ASO SIDE (simplified view for a single user)
# see https://github.com/dmwm/AsyncStageout/wiki

# a few components run in parallel forever

    start(AsynchTransfer)
    start(FTSMonitor)
    start(Reporter)
    start(RetryManager)
    start(DBSPublisher)

def AsynchTransfer:
  while True:
    Poll CouchDB
    if DocumentStatus == NEW or RETRY:
        DocumentStatus = AQUIRED
        FileList += File in this document
    if len(FileList) > some limit (or time passed ?) :
        submit (FTS transfer request)
        Add Json to FTSMonitor dropbox/Input
        reset (FileList)


def FTSMonitor:
  while True:
    for json in dropbox/Input:
        if FTS_status not QUEUED:
            completed = True
        if TimeOut (6 hour):
            completed = True
            status = FAILED
            reason = file_timeout
        if completed :
            write status and reason in dropbox/Output
            remove json from dropbox/Input # ??

def Reporter:
 while True:
    for json in dropbox/Ouput:
        if status == DONE:
          DocumentStatus in CouchDB = DONE
        if status == FAIL:
          if error is recoverable:  # TimeOut is not recoverable
            DocumentStatus in CouchDB = RETRY
          else
            DocumentStatus in CouchDB = FAILED
        remove json from dropbox/Output # ??

def RetryManager:
  while True:
    poll CouchDB
    if DocumentStatus == RETRY:
        sleep (2h) # cooloff
        DocumentStatus = NEW

def DBSPublisher:
  while True:
    poll CounchDB
    if DocumentStatus == DONE and publish=1 and not Published:
        FileList += File in this document
    if len(FileList) > some limit (or 6hours since last publication) :
        publish in DBS
        for file in FileList: Publish flag in CouchDB  = True
        reset (FileList)


===========================================================================

# FTS
# seems it does no retry. So pretty simple. Nothing to say



```

