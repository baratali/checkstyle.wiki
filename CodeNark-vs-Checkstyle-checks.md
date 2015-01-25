The page contains comparison of Checks from diffrent tools.<br>
**Goal**: make a list of checks that can be implemented in Checkstyle.<br>
**Note**: this document is not final. It describes intentions but cannot be treated as roadmap.<br>
Feel fre to modify it or create document that compares Checkstyle checks with other tool's checks.

## CodeNark vs CheckStyle
CodeNark rules http://codenarc.sourceforge.net/codenarc-rule-index.html <br>
Checkstyle rules http://checkstyle.sourceforge.net/checks.html

CodeNark|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
**Basic** |  | |
AssertWithinFinallyBlock  | Low |Is it needed? Do we use assert in PROD code?  
AssignmentInConditional	|InnerAssignment	|
BigDecimalInstantiation	|Medium| Basing on IllegalInstantiation?
BitwiseOperatorInConditional	|Medium|
BooleanGetBoolean	|Medium| Based on IllegalInstantiation?
BrokenNullCheck	|Medium|
BrokenOddnessCheck | Not planned| Don't like it
ClassForName	|Not planned|	Not used on my projects
ComparisonOfTwoConstants |Not planned|
ComparisonWithSelf|Not planned|
ConstantAssertExpression|N/A|Groovy Power Assert specific?
ConstantIfExpression	|Medium|
ConstantTernaryExpression	|Medium|
DeadCode |N/A| Controlled by compiler
DoubleNegative	|Not planned|
DuplicateCaseStatement	|N/A| Controlled by compiler
DuplicateMapKey	|N/A| Controlled by compiler
DuplicateSetValue|N/A|Groovy specific
EmptyCatchBlock	|High|We have issue on that in Checkstyle project, will be done soon for cover Google;s style
EmptyClass	|Not planned|Strange rule
EmptyElseBlock	|High|Basing on EmptyStatement?
EmptyFinallyBlock|High|Basing on EmptyStatement?
EmptyForStatement|High|Basing on EmptyStatement?
EmptyIfStatement|High|Basing on EmptyStatement?
EmptyInstanceInitializer|High|Basing on EmptyStatement?
EmptyMethod|High|Basing on EmptyStatement?
EmptyStaticInitializer|High|Basing on EmptyStatement?
EmptySwitchStatement|High|Basing on EmptyStatement?
EmptySynchronized Statement|High|Basing on EmptyStatement?
EmptyTryBlock|High|Basing on EmptyStatement?
EmptyWhileStatement|High|Basing on EmptyStatement?
EqualsAndHashCode|EqualsHashCode|
EqualsOverloaded	|High|
ExplicitGarbage Collection	|High|
ForLoopShouldBe WhileLoop	|High|
HardCodedWindows FileSeparator	|High|
HardCodedWindows RootDirectory	|Medium|
IntegerGetInteger	|High|
MultipleUnary Operators	|Not planned|Is it needed?
RandomDouble CoercedToZero	|High|
RemoveAllOnSelf	|High|
ReturnFrom FinallyBlock	|High|Exists in sevntu
ThrowException FromFinallyBlock	|High|
**Braces**| |
ElseBlockBraces	|LeftCurly	|
ForStatementBraces	|LeftCurly	|
IfStatementBraces	|LeftCurly	|
WhileStatementBraces	|LeftCurly	|
**Concurrency**| |
BusyWait	|High|
DoubleChecked Locking	|High|
Inconsistent PropertyLocking	|High|
Inconsistent PropertySynchronization	|High|
NestedSynchronization	|High|
StaticCalendar Field	|High|
StaticConnection	|High|
StaticDate FormatField	|High|
StaticMatcherField	|High|
StaticSimple DateFormatField	|High|
SynchronizedMethod	|High|
SynchronizedOn BoxedPrimitive	|High|
SynchronizedOn GetClass	|High|
SynchronizedOn ReentrantLock	|High|
SynchronizedOn String	|High|
SynchronizedOn This	|High|
SynchronizedRead ObjectMethod	|High|
SystemRun FinalizersOnExit	|High|
ThisReference EscapesConstructor	|High|
ThreadGroup	|High|
ThreadLocal NotStaticFinal	|High|
ThreadYield	|High|
UseOfNotifyMethod	|High|
VolatileArray Field	|High|
VolatileLongOr DoubleField	|High|
WaitOutsideOf WhileLoop	|High|
**Convention** | |		
ConfusingTernary	|High|Exists in sevntu
CouldBeElvis	|N/A|Groovy specific
HashtableIs Obsolete	|High|I think IllegalType could do that
IfStatement CouldBeTernary	|High|
InvertedIfElse	|High|Exists in sevntu
LongLiteralWith LowerCaseL|UpperEll|
NoDef	|N/A|Groovy specific
Parameter Reassignment	|High|I do believe we have it, need to recheck
TernaryCould BeElvis|N/A|Groovy specific
VectorIsObsolete|High|that could be done by IllegalImport , but I think we needto have checkthat forbid usage of type at all
**Design** | |
AbstractClass WithPublicConstructor	|High| 	Oposit to MissingCtor
AbstractClass WithoutAbstractMethod	|High|
BooleanMethod ReturnsNull	|High|Exists in sevntu
BuilderMethod WithSideEffects	|High|
CloneableWithout Clone	|High|
CloseWithout Closeable	|High|
CompareToWithout Comparable	|High|
ConstantsOnly Interface	|InterfaceIsType|
EmptyMethodIn AbstractClass	|High|
FinalClassWith ProtectedMember	|High|
Implementation AsType	|IllegalType|
Instanceof	|High|
LocaleSet Default	|High|
PrivateField CouldBeFinal	|FinalLocalVariable|
PublicInstance Field	|VisibilityModifier|
ReturnsNull InsteadOfEmptyArray	|High|Exists in sevntu
ReturnsNull InsteadOfEmptyCollection	|High|Exists in sevntu
SimpleDateFormat MissingLocale	|High|
Stateless Singleton	|High|
ToStringReturns Null	|High|:), that is weird, wecan not predict all stupitity of human
**Dry**| |
DuplicateList Literal	|N/A|Groovy specific	
DuplicateMap Literal	|N/A|Groovy specific	
DuplicateNumber Literal	|MagicNumber|
DuplicateString Literal	|High|
**Enhanced** | |
CloneWithout Cloneable	|High|
JUnitAssertEquals ConstantActualValue	|High|
UnsafeImplementation AsMap |N/A|	Groovy specific	
**Exceptions** | |		
CatchArrayIndexOut OfBoundsException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchError|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchIllegal MonitorState Exception|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchIndexOut OfBoundsException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchNullPointer Exception|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchRuntime Exception|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchThrowable|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
ConfusingClass NamedException	|High|
ExceptionExtends Error	|High|
ExceptionExtends Throwable	|High|
ExceptionNotThrown	|High|
MissingNewInThrow Statement|N/A|	Groovy specific	
ReturnNullFrom CatchBlock	|High|that is questionalble , as it shouldbe covered by OneReturn check
SwallowThreadDeath|Not planned|	Strange rule	
ThrowError|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
ThrowException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
ThrowNull PointerException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
ThrowRuntime Exception|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
ThrowThrowable|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
**Formatting** | |
BlankLine BeforePackage	|EmptyLineSeparator|
BracesForClass	|LeftCurly, RightCurly|
BracesFor ForLoop|LeftCurly, RightCurly|
BracesFor IfElse|LeftCurly, RightCurly|
BracesFor Method|LeftCurly, RightCurly|
BracesFor TryCatchFinally|LeftCurly, RightCurly|
ClassJavadoc|JavaDoc\*|
ClosureStatement OnOpeningLineOf MultipleLineClosure|All indentation checks?|
Consecutive BlankLines|Medium|http://checkstyle.sourceforge.net/ config_whitespace.html#EmptyLineSeparator
FileEnds WithoutNewline|NewlineAtEndOfFile|
LineLength|LineLength|
MissingBlank LineAfterImports|EmptyLineSeparator|
MissingBlank LineAfterPackage|EmptyLineSeparator|
SpaceAfterCatch|\*Whitespace\*|
SpaceAfter ClosingBrace|\*Whitespace\*|
SpaceAfter Comma|\*Whitespace\*|
SpaceAfterFor|\*Whitespace\*|
SpaceAfterIf|\*Whitespace\*|
SpaceAfter OpeningBrace|\*Whitespace\*|
SpaceAfter Semicolon|\*Whitespace\*|
SpaceAfter Switch|\*Whitespace\*|
SpaceAfterWhile|\*Whitespace\*|
SpaceAround ClosureArrow|\*Whitespace\*|
SpaceAround MapEntryColon|\*Whitespace\*|
SpaceAround Operator|\*Whitespace\*|
SpaceBefore ClosingBrace|\*Whitespace\*|
SpaceBefore OpeningBrace|\*Whitespace\*|
TrailingWhitespace|\*Whitespace\*|
**Generic**	| |
IllegalClassMember| Medium|
IllegalClassReference|High|
IllegalPackage Reference|High|
IllegalRegex	|Low|
IllegalString|Low|We have regExp Checks
IllegalSubclass|Low|
RequiredRegex|Low|
RequiredString|Low|
StatelessClass|Low|
**Imports** | |
DuplicateImport	|RedundantImport|
ImportFrom SamePackage|RedundantImport|
ImportFrom SunPackages|RedundantImport|
Misordered StaticImports|ImportOrder|
NoWildcard Imports|AvoidStarImport|
Unnecessary GroovyImport|N/A|Groovy specific	
UnusedImport|UnusedImports|
**Jdbc**| |
DirectConnection Management|Medium|I am not in favor of specific rules, but we could think about illegalMethodCall, and it will skip alot of cases where type is created in one file and getConneciton is called from another file
JdbcConnection Reference|N/A|Groovy specific	
JdbcResultSet Reference|N/A|	Groovy specific	
JdbcStatement Reference|N/A|	Groovy specific	
**Junit**| |
ChainedTest	|High|I have never though abuot that group, as I mostly suppress Checks in Test area, as Tests are hacks and most Checks doe snot work in test classes. But we could think about some useful
CoupledTest Case	|High|
JUnitAssert AlwaysFails	|High|
JUnitAssert AlwaysSucceeds	|High|
JUnitFail WithoutMessage	|High|
JUnitLost Test	|High|
JUnitPublic Field	|High|
JUnitPublic NonTestMethod	|High|
JUnitPublic Property	|High|
JUnitSetUp CallsSuper	|High|
JUnitStyle Assertions	|High|
JUnitTear DownCallsSuper	|High|
JUnitTest MethodWithoutAssert	|High|
JUnitUnnecessary SetUp	|High|
JUnitUnnecessary TearDown	|High|
JUnitUnnecessary ThrowsException	|High|
SpockIgnoreRest Used|N/A|Groovy specific	
UnnecessaryFail	|High|
UseAssertEquals InsteadOfAssertTrue	|High|
UseAssertFalse InsteadOfNegation	|High|
UseAssertNull InsteadOfAssertEquals	|High|
UseAssertSame InsteadOfAssertTrue	|High|
UseAssertTrue InsteadOfAssertEquals	|High|
UseAssertTrue InsteadOfNegation	|High|
**Logging**| |that is good group of checks 
LoggerFor DifferentClass	|High|
LoggerWith WrongModifiers	|High|
LoggingSwallows Stacktrace	|High|consider sevntu issue 286
MultipleLoggers	|High|
PrintStackTrace	|High|
Println	|N/A|Groovy specific	
SystemErrPrint	|High|http://roman-ivanov.blogspot.com/ 2013/10/checkstyle-check-to-detect.html
SystemOutPrint	|High|
**Naming**| |
AbstractClassName|AbstractClassName?|
ClassName|TypeName|
ClassNameSame AsFilename|OuterTypeFilename|
ConfusingMethodName	|High|
FactoryMethodName	|High|
FieldName|MemberName|
InterfaceName	|TypeName|
MethodName	|MethodName|
ObjectOverride MisspelledMethod Name|Low|Do we need it? We have EqualsHashCode that partially resolves the issue
PackageName	|EqualsHashCode|
PackageName MatchesFilePath	|PackageDeclaration|
ParameterName	|ParameterName|
PropertyName	|MemberName|
VariableName	|	LocalVariableName|
**Security**| |	
FileCreate TempFile	|High|
InsecureRandom	|High|
JavaIoPackage Access	|High|
NonFinalPublic Field	|High|
NonFinalSubclass OfSensitiveInterface	|High|
ObjectFinalize	|High|
PublicFinalize Method	|High|
SystemExit	|High|
UnsafeArray Declaration	|High|
**Serialization**	| |	
EnumCustom SerializationIgnored	|High|
SerialPersistent Fields	|High|
SerialVersionUID	|High|
SerializableClass MustDefineSerial VersionUID	|High|
**Size**	| |	
AbcMetric |N/A|(Requires the GMetrics jar)	DEPRECATED	
ClassSize|Similar to FileLength|
CrapMetric|Low| (Requires the GMetrics jar and a Cobertura coverage file)	Hard to implement	
Cyclomatic Complexity|Low| (Requires the GMetrics jar)	Hard to implement	
MethodCount|MethodCount|
MethodSize|MethodLength|
NestedBlock Depth|Nested\*|
**Unnecessary**| |
AddEmptyString	|N/A|It's OK in Java
Consecutive LiteralAppends|N/A|It's OK in Java
Consecutive StringConcatenation|N/A|It's OK in Java
Unnecessary BigDecimalInstantiation|N/A|	Groovy specific	
Unnecessary BigIntegerInstantiation|N/A|	Groovy specific	
Unnecessary BooleanExpression|Medium|Need to extend SimplifyBooleanExpression
Unnecessary BooleanInstantiation	|High|
Unnecessary CallForLastElement|N/A|	Groovy specific	
Unnecessary CallToSubstring	|Medium|
Unnecessary Cast	|High|
Unnecessary CatchBlock|Not planned|Is it really needed?
Unnecessary CollectCall|N/A|Groovy specific	
Unnecessary CollectionCall|Not planned|	Is it really needed?
Unnecessary Constructor	|High|Sevntu
UnnecessaryDef InFieldDeclaration|N/A|	Groovy specific	
UnnecessaryDef InMethodDeclaration|N/A|	Groovy specific	
UnnecessaryDef InVariableDeclaration|N/A| Groovy specific	
UnnecessaryDot Class|N/A|Groovy specific	
UnnecessaryDouble Instantiation	|High|
UnnecessaryElse Statement	|High|that refacrtoring is weird, as it should keep and return as last statement and keep IF-ELSE
UnnecessaryFinal OnPrivateMethod	|High|
UnnecessaryFloat Instantiation	|High|
Unnecessary GString|N/A|	Groovy specific	
Unnecessary Getter|N/A|	Groovy specific	
Unnecessary IfStatement	|High|
Unnecessary InstanceOfCheck	|High|
Unnecessary InstantiationTo GetClass	|High|
Unnecessary IntegerInstantiation	|High|
Unnecessary LongInstantiation	|High|
Unnecessary ModOne|Not planned|Is it needed?
Unnecessary NullCheck|N/A|	Groovy specific	
Unnecessary NullCheckBeforeInstanceOf	|High|
Unnecessary ObjectReferences|N/A|	Groovy specific	
Unnecessary OverridingMethod	|High|
Unnecessary PackageReference	|High|
Unnecessary ParenthesesFor MethodCallWithClosure|N/A|	Groovy specific	
Unnecessary PublicModifier|N/A|	Groovy specific	
Unnecessary ReturnKeyword|N/A|	Groovy specific	
UnnecessarySafe NavigationOperator|N/A|	Groovy specific	
UnnecessarySelf Assignment	|High|
Unnecessary Semicolon|N/A|	Groovy specific	
UnnecessaryString Instantiation	|High|
Unnecessary Substring|N/A|	Groovy specific	
Unnecessary TernaryExpression	|High|
Unnecessary ToString	|High|
Unnecessary TransientModifier	|High|
**Unused**| |
UnusedArray	|High|
UnusedMethod Parameter	|High|
UnusedObject	|High|
UnusedPrivate Field	|High|
UnusedPrivate Method	|High|
UnusedPrivate MethodParameter	|High|
UnusedVariable	|High|
