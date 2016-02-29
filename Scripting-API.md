Scripts are written in Groovy and can use any Groovy classes/methods
(If you are not familiar with Groovy,
[Language Specification](http://www.groovy-lang.org/documentation.html#languagespecification)
[Working with collections](http://groovy-lang.org/groovy-dev-kit.html#_working_with_collections)
can be particularly useful.)

Script can contain one or more implementations of ``Analyzer`` interface *or*
just code with implicit ``data``, ``context`` variables and will be implicitly converted into ``Analyzer`` implementation.

```groovy
import codehistoryminer.publicapi.analysis.Context
import codehistoryminer.publicapi.analysis.Analyzer

interface Analyzer<T> {
	T analyze(List data, Context context)
}
```

TODO liveplugin api
TODO chm.publicapi package


Input data
==========
``data`` parameter is a list of objects corresponding to a line in csv file.
There is no super-type for data objects. Fields can be accessed on objects using column names from csv file.
Note that existing attributes are modifiable and new fields can be assigned: ``o.newAttribute = 123``.

Since input data is read from csv file (which doesn't store information about types),
during deserialization there is an attempt to convert strings into more specific types.
There are attempts to convert csv string value into ``Date``, ``Time``, ``Integer``, ``Double``.
If non of the above works, value is assumed to be a String.

Note that Date and Time classes are located in ``codehistoryminer.publicapi.lang`` package. See their interfaces below.


Transforming data
=================
Each object in input data represents a file change (saved during VCS grabbing).
To make access to data more convenient, there is ``FileChange`` class which wraps data object adding some methods.
Input data can be wrapped at once ``FileChange.wrap(data)`` or each object ``data.collect{ new FileChange(it) }``.
See APIs section below for list of methods available in ``FileChange`` class.

TODO CollectionUtil


Output data
===========
Value returned by the script of ``Analyzer`` implementation will be displayed by the plugin.
If output is ``Collection`` of ``Map``, ``FileChange`` or input data objects,
the output will be converted into temporary csv file and opened in IDE.
Otherwise, output is displayed as popup messages using ``toString()`` method on objects.

There are plans to include more types of output including visualizations.


Context object
==============



Examples
========


APIs
====

```groovy
class Context {
	final Cancelled cancelled
	final Progress progress = new Progress(100)

	void log(String message) {...}
}

public class Progress {
    public Progress setTotal(long total)
    public Progress set(long value)
    public Progress add(long value)
    public Progress complete()
}
```

```groovy
package codehistoryminer.publicapi.analysis.filechange

class FileChange implements DataWrapper, Cloneable {
	static FileChange wrap(data)
	static Collection<FileChange> wrap(Collection collection)
	static List<FileChange> useLatestNameForMovedFiles(List<FileChange> events, Context context = Context.none)

	ChangeType getFileChangeType()
	void setFileChangeType(ChangeType changeType)

	Date getCommitDate()
	String fullFileName()
	String nonEmptyPackageName()
	String nonEmptyFileName()
	String fileExtension()

	@Override getData()
	@Override FileChange clone()
}
enum ChangeType {
	ADDED,
	MODIFIED,
	DELETED,
	MOVED
}
```


```java
package codehistoryminer.publicapi.lang;

public class Date implements Comparable<Date> {
    public static Date today()
    public static Date today(TimeZone timeZone)
    public Date(Time time)
    public Date(java.util.Date javaDate)
    public Date(java.util.Date javaDate, TimeZone timeZone)
    public static Date zero()
    public static Date zero(TimeZone timeZone)

    public Date withTimeZone(TimeZone timeZone)
    public TimeZone timeZone()
    public java.util.Date javaDate()

    public boolean after(Date that)
    public boolean afterOrEqual(Date that)
    public boolean before(Date that)
    public boolean beforeOrEqual(Date that)

    public Date shiftDays(int value)
    public Date shift(int value, int calendarField)
    public long distance(Date that)

    public String format(Formatter formatter)

    @Override public int compareTo(@NotNull Date that)
    @Override public boolean equals(Object o)
    @Override public int hashCode()

    public static class Formatter {
        public static final Formatter ddMMyyyy = new Formatter("ddMMyyyy");
        public static final Formatter dd_MM_yyyy = new Formatter("dd/MM/yyyy");
        public static final Formatter d__MMM__yyyy = new Formatter("d MMM yyyy");
        public static final Formatter dd__MMM__yyyy = new Formatter("dd MMM yyyy");
        public static final Formatter ISO1806 = new Formatter("yyyy-MM-dd'T'HH:mm:ssZ");
	}
}
```

```java
public class Time implements Comparable<Time> {
    private final java.util.Date javaDate;
    private final TimeZone timeZone;

    public Time(java.util.Date javaDate)
    public Time(java.util.Date javaDate, TimeZone timeZone)
	public static Time now()
    public static Time now(TimeZone timeZone)
    public static Time zero()
    public static Time zero(TimeZone timeZone)
    public TimeZone timeZone()
    public Time withTimeZone(TimeZone timeZone)

    public Date toDate()
    public long millis()
    public java.util.Date javaDate()

    public Time floorToDay()
    public Time floorToWeek()
    public Time floorToMonth()
    public Time floorTo(Interval interval)
    public Time shift(int value, int calendarField)

    public int get(int calendarField)
    public int dayOfWeek()
    public int hour()
    public int minute()
  	public Collection<Time> timeRange(Time toTime, Time.Interval interval)

    public boolean after(Time time)
    public boolean before(Time time)
    public boolean beforeOrEqual(Time that)
    public boolean afterOrEqual(Time time)

    public String format(Formatter formatter)

	@Override public int compareTo(@NotNull Time that)
    @Override public String toString()
    @Override public boolean equals(Object o)
    @Override public int hashCode()

    public static class Formatter {
        public static final Formatter dd_MM_yyyy = new Formatter("dd/MM/yyyy");
        public static final Formatter kkmm_dd_MM_yyyy = new Formatter("kk:mm dd/MM/yyyy");
        public static final Formatter kkmmss_dd_MM_yyyy = new Formatter("kk:mm:ss dd/MM/yyyy");
        public static final Formatter kkmmsss_dd_MM_yyyy = new Formatter("kk:mm:ss.SSS dd/MM/yyyy");
        public static final Formatter yyyy_MM_dd_HHmmss_Z = new Formatter("yyyy-MM-dd HH:mm:ss Z");
        public static final Formatter ISO1806 = new Formatter("yyyy-MM-dd'T'HH:mm:ssZ");
    }
```