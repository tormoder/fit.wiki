The main decoding interface is listed below. See
[godoc](https://godoc.org/github.com/tormoder/fit) for a complete list of FIT
types and messages.





## func CheckIntegrity
``` go
func CheckIntegrity(r io.Reader, headerOnly bool) error
```
CheckIntegrity verifies the FIT header and file CRC. Only the header CRC is
verified if headerOnly is true.



## type Fit
``` go
type Fit struct {
    // Header is the FIT file header.
    Header Header

    // CRC is the FIT file CRC.
    CRC uint16

    // FileId is a message required for all FIT files.
    FileId FileIdMsg

    // Common messages for all FIT file types.
    FileCreator          *FileCreatorMsg
    TimestampCorrelation *TimestampCorrelationMsg
    DeviceInfo           *DeviceInfoMsg

    // UnknownMessages is a map that maps an unknown message number to how
    // many times the message was encountered during encoding.
    UnknownMessages map[MesgNum]int

    // UnknownFields is a map that maps an unknown field to how many times
    // the field was encountered during encoding.
    UnknownFields map[UnknownField]int
    // contains filtered or unexported fields
}
```
Fit represents a decoded FIT file.









### func Decode
``` go
func Decode(r io.Reader) (*Fit, error)
```
Decode reads a FIT file from r and returns it as a *Fit.




### func (\*Fit) Activity
``` go
func (f *Fit) Activity() (*ActivityFile, error)
```
Activity returns f's Activity file. An error is returned if the FIT file is
not of type activity.



### func (\*Fit) ActivitySummary
``` go
func (f *Fit) ActivitySummary() (*ActivitySummaryFile, error)
```
ActivitySummary returns f's ActivitySummary file. An error is returned if the FIT file is
not of type activity summary.



### func (\*Fit) BloodPressure
``` go
func (f *Fit) BloodPressure() (*BloodPressureFile, error)
```
BloodPressure returns f's BloodPressure file. An error is returned if the FIT file is
not of type blood pressure.



### func (\*Fit) Course
``` go
func (f *Fit) Course() (*CourseFile, error)
```
Course returns f's Course file. An error is returned if the FIT file is
not of type course.



### func (\*Fit) Device
``` go
func (f *Fit) Device() (*DeviceFile, error)
```
Device returns f's Device file. An error is returned if the FIT file is
not of type device.



### func (\*Fit) FileType
``` go
func (f *Fit) FileType() File
```
FileType returns the FIT file type.



### func (\*Fit) Goals
``` go
func (f *Fit) Goals() (*GoalsFile, error)
```
Goals returns f's Goals file. An error is returned if the FIT file is
not of type goals.



### func (\*Fit) MonitoringA
``` go
func (f *Fit) MonitoringA() (*MonitoringAFile, error)
```
MonitoringA returns f's MonitoringA file. An error is returned if the FIT file is
not of type monitoring A.



### func (\*Fit) MonitoringB
``` go
func (f *Fit) MonitoringB() (*MonitoringBFile, error)
```
MonitoringB returns f's MonitoringB file. An error is returned if the FIT file is
not of type monitoring B.



### func (\*Fit) MonitoringDaily
``` go
func (f *Fit) MonitoringDaily() (*MonitoringDailyFile, error)
```
MonitoringDaily returns f's MonitoringDaily file. An error is returned if the FIT file is
not of type monitoring daily.



### func (\*Fit) Schedules
``` go
func (f *Fit) Schedules() (*SchedulesFile, error)
```
Schedules returns f's Schedules file. An error is returned if the FIT file is
not of type schedules.



### func (\*Fit) Segment
``` go
func (f *Fit) Segment() (*SegmentFile, error)
```
Segment returns f's Segment file. An error is returned if the FIT file is
not of type segment.



### func (\*Fit) SegmentList
``` go
func (f *Fit) SegmentList() (*SegmentListFile, error)
```
SegmentList returns f's SegmentList file. An error is returned if the FIT file is
not of type segment list.



### func (\*Fit) Settings
``` go
func (f *Fit) Settings() (*SettingsFile, error)
```
Settings returns f's Settings file. An error is returned if the FIT file is
not of type settings.



### func (\*Fit) Sport
``` go
func (f *Fit) Sport() (*SportFile, error)
```
Sport returns f's Sport file. An error is returned if the FIT file is
not of type sport.



### func (\*Fit) Totals
``` go
func (f *Fit) Totals() (*TotalsFile, error)
```
Totals returns f's Totals file. An error is returned if the FIT file is
not of type totals.



### func (\*Fit) Weight
``` go
func (f *Fit) Weight() (*WeightFile, error)
```
Weight returns f's Weight file. An error is returned if the FIT file is
not of type weight.



### func (\*Fit) Workout
``` go
func (f *Fit) Workout() (*WorkoutFile, error)
```
Workout returns f's Workout file. An error is returned if the FIT file is
not of type workout.



## type Header
``` go
type Header struct {
    Size            byte
    ProtocolVersion byte
    ProfileVersion  uint16
    DataSize        uint32
    DataType        [4]byte
    CRC             uint16
}
```
Header represents a FIT file header.









### func DecodeHeader
``` go
func DecodeHeader(r io.Reader) (Header, error)
```
DecodeHeader returns the FIT file header without decoding the entire FIT
file.


### func DecodeHeaderAndFileID
``` go
func DecodeHeaderAndFileID(r io.Reader) (Header, FileIdMsg, error)
```
DecodeHeaderAndFileID returns the FIT file header and FileId message without
decoding the entire FIT file. The FileId message must be present in all FIT
files.




### func (Header) CheckIntegrity
``` go
func (h Header) CheckIntegrity() error
```
CheckIntegrity verifies the FIT header CRC.



### func (Header) MarshalJSON
``` go
func (h Header) MarshalJSON() ([]byte, error)
```
MarshalJSON implements the json.Marshaler interface.



### func (Header) String
``` go
func (h Header) String() string
```








- - -
Generated by [godoc2md](http://godoc.org/github.com/davecheney/godoc2md)