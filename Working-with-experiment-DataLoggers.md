# Creating logger
- Create data logger: `DataStreamLogger motionLogger = new DataStreamLogger("Motion");`
- Add to ExperimentSystem to automatically configure: `ExperimentSystem.AddExperimentLogger(motionLogger);`
# Initialising log:
- Add new file: `motionLogger.AddNewLogFile(1, iterationNumber, motionDataFormat);`