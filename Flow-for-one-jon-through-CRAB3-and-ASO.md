code block test

    def test():
       this is a test
       for a in two:
           try:
                 pippo
           except:
       

```
=======================================================

# THE DAG NODE

def TheDAG_Node() :
  Execute(PreJob)     # possibly effectively incorporates a delay for HC
 
  Submit (HTCondor Job)  # on the vanilla pool aka grid

  Execute (PostJob)

  if PostJobExitCode == 1:
      Go Back To The Beginning # (is there max try# ?) 
  else:
      Terminate

def PostJob():

    if HTCondorJob == OK:
        ProcessStageOut()
    else:
        Retry()

def ProcessStageOut():
    if JobWrapperOnWorkerNodeFailedToPutDocInCouchDB:
        try:
            PutDocumentInCounchDB (status=NEW. ntry=3?)
        except:
            pass # ?? what does it do if can't write to Couch ?

    try:
        UploadMetaDataInOracle (ntry = 3 ?)
    except:
        pass # ??? what does it do if can't write to Oracle ?
        fail # ??? 

    while DocumentStatusInCouchDB == NEW or AQUIRED:
        Sleep and PollCouch

    if DocumentStatusInCouchDB == DONE:
        ExitCode = 0
        ExitFromPostJob

    if DocumentStatusInCouchDB == FAILED:
        if FailReason == TimeOut:
            Possibly Do Something Special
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
    if DocumentStatus == NEW:
        DocumentStatus = AQUIRED
        FileList += File in this document
    if len(FileList) > sme limit (or time passed ?) :
        submit (FTS transfer request)
        Add Json to FTSMonitor dropbox/Input
        reset (FileList)


def FTSMonitor:
  while True:
    for json in dropbox/Input:
        check FTS status
        if completed :
            write status in dropbox/Output
            remove json from dropbox/Input # ??
        # anything about timeout ?

def Reporter:
 while True:
    for json in dropbox/Ouput:
        DocumentStatus in CouchDB = DONE or FAILED
        remove json from dropbox/Output # ??

def RetryManager:
  while True:
    poll CouchDB
    if DocumentStatus == FAILED:
        DocumentStatus = NEW
        # that is what I get from stage diagram, but.. ??? What does this really do ?
        # code in GIT has not been touched since 2014... bad sign ?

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
# does it do retries ?

```
