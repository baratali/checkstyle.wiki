The page contains comparison of Checks from diffrent tools.<br>
**Goal**: make a list of checks that can be implemented in Checkstyle.<br>
**Note**: this document is not final. It describes intentions but cannot be treated as roadmap.<br>
Feel fre to modify it or create document that compares Checkstyle checks with other tool's checks.

## CodeNark vs CheckStyle
CodeNark rules http://codenarc.sourceforge.net/codenarc-rule-index.html <br>
Checkstyle rules http://checkstyle.sourceforge.net/checks.html


CodeNark|CheckStyle check <br> or implementation <br> priotiry|Comments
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
EmptySynchronizedStatement|High|Basing on EmptyStatement?
EmptyTryBlock|High|Basing on EmptyStatement?
EmptyWhileStatement|High|Basing on EmptyStatement?
EqualsAndHashCode|EqualsHashCode|
EqualsOverloaded	|High|
ExplicitGarbageCollection	|High|
ForLoopShouldBeWhileLoop	|High|
HardCodedWindowsFileSeparator	|High|
HardCodedWindowsRootDirectory	|Medium|
IntegerGetInteger	|High|
MultipleUnaryOperators	|Not planned|Is it needed?
RandomDoubleCoercedToZero	|High|
RemoveAllOnSelf	|High|
ReturnFromFinallyBlock	|High|Exists in sevntu
ThrowExceptionFromFinallyBlock	|High|
**Braces**| |
ElseBlockBraces	|LeftCurly	|
ForStatementBraces	|LeftCurly	|
IfStatementBraces	|LeftCurly	|
WhileStatementBraces	|LeftCurly	|
**Concurrency**| |
BusyWait	|High|
DoubleCheckedLocking	|High|
InconsistentPropertyLocking	|High|
InconsistentPropertySynchronization	|High|
NestedSynchronization	|High|
StaticCalendarField	|High|
StaticConnection	|High|
StaticDateFormatField	|High|
StaticMatcherField	|High|
StaticSimpleDateFormatField	|High|
SynchronizedMethod	|High|
SynchronizedOnBoxedPrimitive	|High|
SynchronizedOnGetClass	|High|
SynchronizedOnReentrantLock	|High|
SynchronizedOnString	|High|
SynchronizedOnThis	|High|
SynchronizedReadObjectMethod	|High|
SystemRunFinalizersOnExit	|High|
ThisReferenceEscapesConstructor	|High|
ThreadGroup	|High|
ThreadLocalNotStaticFinal	|High|
ThreadYield	|High|
UseOfNotifyMethod	|High|
VolatileArrayField	|High|
VolatileLongOrDoubleField	|High|
WaitOutsideOfWhileLoop	|High|
**Convention** | |		
ConfusingTernary	|High|
CouldBeElvis	|N/A|Groovy specific
HashtableIsObsolete	|High|
IfStatementCouldBeTernary	|High|
InvertedIfElse	|High|
LongLiteralWithLowerCaseL|UpperEll|
NoDef	|N/A|Groovy specific
ParameterReassignment	|High|
TernaryCouldBeElvis|N/A|Groovy specific
VectorIsObsolete	|High|
**Design** | |
AbstractClassWithPublicConstructor	|High| 	Oposit to MissingCtor
AbstractClassWithoutAbstractMethod	|High|
BooleanMethodReturnsNull	|High|
BuilderMethodWithSideEffects	|High|
CloneableWithoutClone	|High|
CloseWithoutCloseable	|High|
CompareToWithoutComparable	|High|
ConstantsOnlyInterface	|InterfaceIsType|
EmptyMethodInAbstractClass	|High|
FinalClassWithProtectedMember	|High|
ImplementationAsType	|IllegalType|
Instanceof	|High|
LocaleSetDefault	|High|
PrivateFieldCouldBeFinal	|FinalLocalVariable|
PublicInstanceField	|VisibilityModifier|
ReturnsNullInsteadOfEmptyArray	|High|
ReturnsNullInsteadOfEmptyCollection	|High|
SimpleDateFormatMissingLocale	|High|
StatelessSingleton	|High|
ToStringReturnsNull	|High|
**Dry**| |
DuplicateListLiteral	|N/A|Groovy specific	
DuplicateMapLiteral	|N/A|Groovy specific	
DuplicateNumberLiteral	|MagicNumber|
DuplicateStringLiteral	|High|
**Enhanced** | |
CloneWithoutCloneable	|High|
JUnitAssertEqualsConstantActualValue	|High|
UnsafeImplementationAsMap |N/A|	Groovy specific	
**Exceptions** | |		
CatchArrayIndexOutOfBoundsException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchError|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchIllegalMonitorStateException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchIndexOutOfBoundsException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchNullPointerException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchRuntimeException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchThrowable|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
ConfusingClassNamedException	|High|
ExceptionExtendsError	|High|
ExceptionExtendsThrowable	|High|
ExceptionNotThrown	|High|
MissingNewInThrowStatement|N/A|	Groovy specific	
ReturnNullFromCatchBlock	|High|
SwallowThreadDeath|Not planned|	Strange rule	
ThrowError|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
ThrowException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
ThrowNullPointerException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
ThrowRuntimeException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
ThrowThrowable|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
**Formatting** | |
BlankLineBeforePackage	|EmptyLineSeparator|
BracesForClass	|LeftCurly, RightCurly|
BracesForForLoop|LeftCurly, RightCurly|
BracesForIfElse|LeftCurly, RightCurly|
BracesForMethod|LeftCurly, RightCurly|
BracesForTryCatchFinally|LeftCurly, RightCurly|
ClassJavadoc|JavaDoc\*|
ClosureStatementOnOpeningLineOfMultipleLineClosure|All indentation checks?|
ConsecutiveBlankLines|Medium|
FileEndsWithoutNewline|NewlineAtEndOfFile|
LineLength|LineLength|
MissingBlankLineAfterImports|EmptyLineSeparator|
MissingBlankLineAfterPackage|EmptyLineSeparator|
SpaceAfterCatch	Present|\*Whitespace\*|
SpaceAfterClosingBrace|\*Whitespace\*|
SpaceAfterComma|\*Whitespace\*|
SpaceAfterFor|\*Whitespace\*|
SpaceAfterIf|\*Whitespace\*|
SpaceAfterOpeningBrace|\*Whitespace\*|
SpaceAfterSemicolon|\*Whitespace\*|
SpaceAfterSwitch|\*Whitespace\*|
SpaceAfterWhile|\*Whitespace\*|
SpaceAroundClosureArrow|\*Whitespace\*|
SpaceAroundMapEntryColon|\*Whitespace\*|
SpaceAroundOperator|\*Whitespace\*|
SpaceBeforeClosingBrace|\*Whitespace\*|
SpaceBeforeOpeningBrace|\*Whitespace\*|
TrailingWhitespace|\*Whitespace\*|
**Generic**	| |
IllegalClassMember| Medium|
IllegalClassReference|High|
IllegalPackageReference|High|
IllegalRegex	|Low|
IllegalString|Low|
IllegalSubclass|Low|
RequiredRegex|Low|
RequiredString|Low|
StatelessClass|Low|
**Imports** | |
DuplicateImport	|RedundantImport|
ImportFromSamePackage|RedundantImport|
ImportFromSunPackages|RedundantImport|
MisorderedStaticImports|ImportOrder|
NoWildcardImports|AvoidStarImport|
UnnecessaryGroovyImport|N/A|Groovy specific	
UnusedImport|UnusedImports|
**Jdbc**| |
DirectConnectionManagement|Medium|
JdbcConnectionReference|N/A|Groovy specific	
JdbcResultSetReference|N/A|	Groovy specific	
JdbcStatementReference|N/A|	Groovy specific	
**Junit**| |
ChainedTest	|High|
CoupledTestCase	|High|
JUnitAssertAlwaysFails	|High|
JUnitAssertAlwaysSucceeds	|High|
JUnitFailWithoutMessage	|High|
JUnitLostTest	|High|
JUnitPublicField	|High|
JUnitPublicNonTestMethod	|High|
JUnitPublicProperty	|High|
JUnitSetUpCallsSuper	|High|
JUnitStyleAssertions	|High|
JUnitTearDownCallsSuper	|High|
JUnitTestMethodWithoutAssert	|High|
JUnitUnnecessarySetUp	|High|
JUnitUnnecessaryTearDown	|High|
JUnitUnnecessaryThrowsException	|High|
SpockIgnoreRestUsed|N/A|Groovy specific	
UnnecessaryFail	|High|
UseAssertEqualsInsteadOfAssertTrue	|High|
UseAssertFalseInsteadOfNegation	|High|
UseAssertNullInsteadOfAssertEquals	|High|
UseAssertSameInsteadOfAssertTrue	|High|
UseAssertTrueInsteadOfAssertEquals	|High|
UseAssertTrueInsteadOfNegation	|High|
**Logging**| |
LoggerForDifferentClass	|High|
LoggerWithWrongModifiers	|High|
LoggingSwallowsStacktrace	|High|
MultipleLoggers	|High|
PrintStackTrace	|High|
Println	|N/A|Groovy specific	
SystemErrPrint	|High|
SystemOutPrint	|High|
**Naming**| |
AbstractClassName|AbstractClassName?|
ClassName|TypeName|
ClassNameSameAsFilename|OuterTypeFilename|
ConfusingMethodName	|High|
FactoryMethodName	|High|
FieldName|MemberName|
InterfaceName	|TypeName|
MethodName	|MethodName|
ObjectOverrideMisspelledMethodName|Low|Do we need it? We have EqualsHashCode that partially resolves the issue
PackageName	|EqualsHashCode|
PackageNameMatchesFilePath	|PackageDeclaration|
ParameterName	|ParameterName|
PropertyName	|MemberName|
VariableName	|	LocalVariableName|
**Security**| |	
FileCreateTempFile	|High|
InsecureRandom	|High|
JavaIoPackageAccess	|High|
NonFinalPublicField	|High|
NonFinalSubclassOfSensitiveInterface	|High|
ObjectFinalize	|High|
PublicFinalizeMethod	|High|
SystemExit	|High|
UnsafeArrayDeclaration	|High|
**Serialization**	| |	
EnumCustomSerializationIgnored	|High|
SerialPersistentFields	|High|
SerialVersionUID	|High|
SerializableClassMustDefineSerialVersionUID	|High|
**Size**	| |	
AbcMetric |N/A|(Requires the GMetrics jar)	DEPRECATED	
ClassSize|Similar to FileLength|
CrapMetric|Low| (Requires the GMetrics jar and a Cobertura coverage file)	Hard to implement	
CyclomaticComplexity|Low| (Requires the GMetrics jar)	Hard to implement	
MethodCount|MethodCount|
MethodSize|MethodLength|
NestedBlockDepth|Nested\*|
**Unnecessary**| |
AddEmptyString	|N/A|It's OK in Java
ConsecutiveLiteralAppends|N/A|It's OK in Java
ConsecutiveStringConcatenation|N/A|It's OK in Java
UnnecessaryBigDecimalInstantiation|N/A|	Groovy specific	
UnnecessaryBigIntegerInstantiation|N/A|	Groovy specific	
UnnecessaryBooleanExpression|Medium|Need to extend SimplifyBooleanExpression
UnnecessaryBooleanInstantiation	|High|
UnnecessaryCallForLastElement|N/A|	Groovy specific	
UnnecessaryCallToSubstring	|Medium|
UnnecessaryCast	|High|
UnnecessaryCatchBlock|Not planned|Is it really needed?
UnnecessaryCollectCall|N/A|Groovy specific	
UnnecessaryCollectionCall|Not planned|	Is it really needed?
UnnecessaryConstructor	|High|
UnnecessaryDefInFieldDeclaration|N/A|	Groovy specific	
UnnecessaryDefInMethodDeclaration|N/A|	Groovy specific	
UnnecessaryDefInVariableDeclaration|N/A| Groovy specific	
UnnecessaryDotClass|N/A|Groovy specific	
UnnecessaryDoubleInstantiation	|High|
UnnecessaryElseStatement	|High|
UnnecessaryFinalOnPrivateMethod	|High|
UnnecessaryFloatInstantiation	|High|
UnnecessaryGString|N/A|	Groovy specific	
UnnecessaryGetter|N/A|	Groovy specific	
UnnecessaryIfStatement	|High|
UnnecessaryInstanceOfCheck	|High|
UnnecessaryInstantiationToGetClass	|High|
UnnecessaryIntegerInstantiation	|High|
UnnecessaryLongInstantiation	|High|
UnnecessaryModOne|Not planned|Is it needed?
UnnecessaryNullCheck|N/A|	Groovy specific	
UnnecessaryNullCheckBeforeInstanceOf	|High|
UnnecessaryObjectReferences|N/A|	Groovy specific	
UnnecessaryOverridingMethod	|High|
UnnecessaryPackageReference	|High|
UnnecessaryParenthesesForMethodCallWithClosure|N/A|	Groovy specific	
UnnecessaryPublicModifier|N/A|	Groovy specific	
UnnecessaryReturnKeyword|N/A|	Groovy specific	
UnnecessarySafeNavigationOperator|N/A|	Groovy specific	
UnnecessarySelfAssignment	|High|
UnnecessarySemicolon|N/A|	Groovy specific	
UnnecessaryStringInstantiation	|High|
UnnecessarySubstring|N/A|	Groovy specific	
UnnecessaryTernaryExpression	|High|
UnnecessaryToString	|High|
UnnecessaryTransientModifier	|High|
**Unused**| |
UnusedArray	|High|
UnusedMethodParameter	|High|
UnusedObject	|High|
UnusedPrivateField	|High|
UnusedPrivateMethod	|High|
UnusedPrivateMethodParameter	|High|
UnusedVariable	|High|

