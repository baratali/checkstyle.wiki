The page contains comparison of Checks from diffrent tools.<br>
**Goal**: make a list of checks that can be implemented in Checkstyle.<br>
**Note**: this document is not final. It describes intentions but cannot be treated as roadmap.<br>
Feel fre to modify it or create document that compares Checkstyle checks with other tool's checks.

## CodeNark vs CheckStyle
CodeNark rules http://codenarc.sourceforge.net/codenarc-rule-index.html <br>
Checkstyle rules http://checkstyle.sourceforge.net/checks.html

CodeNark **Basic**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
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
EmptyCatchBlock	|High|We have issue on that in Checkstyle project, will be done soon for cover Google's style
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

CodeNark **Braces**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
ElseBlockBraces	|LeftCurly	|
ForStatementBraces	|LeftCurly	|
IfStatementBraces	|LeftCurly	|
WhileStatementBraces	|LeftCurly	|

CodeNark **Concurrency**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
BusyWait	|High|
DoubleCheckedLocking	|High|
InconsistentPropertyLocking	|High|
<div style="word-wrap: break-word">InconsistentPropertySynchronization</div>	|High|
NestedSynchronization	|High|
StaticCalendarField	|High|
StaticConnection	|High|
StaticDateFormatField	|High|
StaticMatcherField	|High|
<div style="word-wrap: break-word">StaticSimpleDateFormatField</div>	|High|
SynchronizedMethod	|High|
<div style="word-wrap: break-word">SynchronizedOnBoxedPrimitive</div>	|High|
<div style="word-wrap: break-word">SynchronizedOnGetClass</div>	|High|
<div style="word-wrap: break-word">SynchronizedOnReentrantLock</div>	|High|
SynchronizedOnString	|High|
SynchronizedOnThis	|High|
<div style="word-wrap: break-word">SynchronizedReadObjectMethod</div>	|High|
SystemRunFinalizersOnExit	|High|
<div style="word-wrap: break-word">ThisReferenceEscapesConstructor</div>	|High|
ThreadGroup	|High|
ThreadLocalNotStaticFinal	|High|
ThreadYield	|High|
UseOfNotifyMethod	|High|
VolatileArrayField	|High|
VolatileLongOrDoubleField	|High|
WaitOutsideOfWhileLoop	|High|

CodeNark **Convention**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
ConfusingTernary	|High|Exists in sevntu
CouldBeElvis	|N/A|Groovy specific
HashtableIsObsolete	|High|I think IllegalType could do that
<div style="word-wrap: break-word">IfStatementCouldBeTernary</div>	|High|
InvertedIfElse	|High|Exists in sevntu
<div style="word-wrap: break-word">LongLiteralWithLowerCaseL</div>|UpperEll|
NoDef	|N/A|Groovy specific
ParameterReassignment	|High|I do believe we have it, need to recheck
TernaryCouldBeElvis|N/A|Groovy specific
VectorIsObsolete|High|that could be done by IllegalImport , but I think we needto have checkthat forbid usage of type at all

CodeNark **Design**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
<div style="word-wrap: break-word">AbstractClassWithPublicConstructor</div>	|High| 	Oposit to MissingCtor
<div style="word-wrap: break-word">AbstractClassWithoutAbstractMethod</div>	|High|
<div style="word-wrap: break-word">BooleanMethodReturnsNull</div>	|High|Exists in sevntu
<div style="word-wrap: break-word">BuilderMethodWithSideEffects</div>	|High|
CloneableWithoutClone	|High|
CloseWithoutCloseable	|High|
<div style="word-wrap: break-word">CompareToWithoutComparable</div>	|High|
ConstantsOnlyInterface	|InterfaceIsType|
EmptyMethodInAbstractClass	|High|
<div style="word-wrap: break-word">FinalClassWithProtectedMember</div>	|High|
ImplementationAsType	|IllegalType|
Instanceof	|High|
LocaleSetDefault	|High|
PrivateFieldCouldBeFinal	|FinalLocalVariable|
PublicInstanceField	|VisibilityModifier|
<div style="word-wrap: break-word">ReturnsNullInsteadOfEmptyArray</div>	|High|Exists in sevntu
<div style="word-wrap: break-word">ReturnsNullInsteadOfEmptyCollection</div>	|High|Exists in sevntu
<div style="word-wrap: break-word">SimpleDateFormatMissingLocale</div>	|High|
StatelessSingleton	|High|
ToStringReturnsNull	|High|:), that is weird, wecan not predict all stupitity of human

CodeNark **Dry**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
DuplicateListLiteral	|N/A|Groovy specific	
DuplicateMapLiteral	|N/A|Groovy specific	
DuplicateNumberLiteral	|MagicNumber|
DuplicateStringLiteral	|High|

CodeNark **Enhanced**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
CloneWithoutCloneable	|High|
<div style="word-wrap: break-word">JUnitAssertEqualsConstantActualValue</div>	|High|
UnsafeImplementationAsMap |N/A|	Groovy specific	

CodeNark **Exceptions**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
<div style="word-wrap: break-word">CatchArrayIndexOutOfBoundsException</div>|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchError|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
<div style="word-wrap: break-word">CatchIllegalMonitorStateException</div>|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
<div style="word-wrap: break-word">CatchIndexOutOfBoundsException</div>|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
<div style="word-wrap: break-word">CatchNullPointerException</div>|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchRuntimeException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
CatchThrowable|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
<div style="word-wrap: break-word">ConfusingClassNamedException</div>	|High|
ExceptionExtendsError	|High|
ExceptionExtendsThrowable	|High|
ExceptionNotThrown	|High|
<div style="word-wrap: break-word">MissingNewInThrowStatement</div>|N/A|	Groovy specific	
ReturnNullFromCatchBlock	|High|that is questionalble , as it shouldbe covered by OneReturn check
SwallowThreadDeath|Not planned|	Strange rule	
ThrowError|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
ThrowException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
<div style="word-wrap: break-word">ThrowNullPointerException</div>|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
ThrowRuntimeException|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.
ThrowThrowable|IllegalCatch|Can be defined by IllegalCatch. Need to describe configuration in docs.

CodeNark **Formatting**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
<div style="word-wrap: break-word">BlankLineBeforePackage</div>	|EmptyLineSeparator|
BracesForClass	|LeftCurly,<br> RightCurly|
BracesFor ForLoop|LeftCurly,<br> RightCurly|
BracesFor IfElse|LeftCurly,<br> RightCurly|
BracesFor Method|LeftCurly,<br> RightCurly|
BracesFor TryCatchFinally|LeftCurly,<br> RightCurly|
ClassJavadoc|JavaDoc\*|
ClosureStatementOnOpeningLine&#8203;OfMultipleLineClosure|All indentation checks?|
ConsecutiveBlankLines|Medium|[EmptyLineSeparator](http://checkstyle.sourceforge.net/config_whitespace.html#EmptyLineSeparator)
FileEndsWithoutNewline|NewlineAtEndOfFile|
LineLength|LineLength|
<div style="word-wrap: break-word">MissingBlankLineAfterImports</div>|EmptyLineSeparator|
<div style="word-wrap: break-word">MissingBlankLineAfterPackage</div>|EmptyLineSeparator|
SpaceAfterCatch|\*Whitespace\*|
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

CodeNark **Generic**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
IllegalClassMember| Medium|
IllegalClassReference|High|
IllegalPackageReference|High|
IllegalRegex	|Low|
IllegalString|Low|We have regExp Checks
IllegalSubclass|Low|
RequiredRegex|Low|
RequiredString|Low|
StatelessClass|Low|

CodeNark **Imports**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
DuplicateImport	|RedundantImport|
ImportFromSamePackage|RedundantImport|
ImportFromSunPackages|RedundantImport|
MisorderedStaticImports|ImportOrder|
NoWildcardImports|AvoidStarImport|
UnnecessaryGroovyImport|N/A|Groovy specific	
UnusedImport|UnusedImports|

CodeNark **Jdbc**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
DirectConnectionManagement|Medium|I am not in favor of specific rules, but we could think about illegalMethodCall, and it will skip alot of cases where type is created in one file and getConneciton is called from another file
JdbcConnectionReference|N/A|Groovy specific	
JdbcResultSetReference|N/A|	Groovy specific	
JdbcStatementReference|N/A|	Groovy specific	

CodeNark **Junit**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
ChainedTest	|High|I have never though abuot that group, as I mostly suppress Checks in Test area, as Tests are hacks and most Checks doe snot work in test classes. But we could think about some useful
CoupledTestCase	|High|
JUnitAssertAlwaysFails	|High|
JUnitAssertAlwaysSucceeds	|High|
JUnitFailWithoutMessage	|High|
JUnitLostTest	|High|
JUnitPublicField	|High|
<div style="word-wrap: break-word">JUnitPublicNonTestMethod</div>	|High|
JUnitPublicProperty	|High|
JUnitSetUpCallsSuper	|High|
JUnitStyleAssertions	|High|
JUnitTearDownCallsSuper	|High|
<div style="word-wrap: break-word">JUnitTestMethodWithoutAssert</div>	|High|
JUnitUnnecessarySetUp	|High|
JUnitUnnecessaryTearDown	|High|
<div style="word-wrap: break-word">JUnitUnnecessaryThrowsException</div>	|High|
SpockIgnoreRestUsed|N/A|Groovy specific	
UnnecessaryFail	|High|
<div style="word-wrap: break-word">UseAssertEqualsInsteadOfAssertTrue</div>	|High|
<div style="word-wrap: break-word">UseAssertFalseInsteadOfNegation</div>	|High|
<div style="word-wrap: break-word">UseAssertNullInsteadOfAssertEquals</div>	|High|
<div style="word-wrap: break-word">UseAssertSameInsteadOfAssertTrue</div>	|High|
<div style="word-wrap: break-word">UseAssertTrueInsteadOfAssertEquals</div>	|High|
<div style="word-wrap: break-word">UseAssertTrueInsteadOfNegation</div>	|High|

CodeNark **Logging**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
LoggerForDifferentClass	|High|that is good group of checks 
LoggerWithWrongModifiers	|High|
LoggingSwallowsStacktrace	|High|consider sevntu issue 286
MultipleLoggers	|High|
PrintStackTrace	|High|
Println	|N/A|Groovy specific	
SystemErrPrint	|High|[check to detect](http://roman-ivanov.blogspot.com/ 2013/10/checkstyle-check-to-detect.html)
SystemOutPrint	|High|

CodeNark **Naming**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
AbstractClassName|AbstractClassName?|
ClassName|TypeName|
ClassNameSameAsFilename|OuterTypeFilename|
ConfusingMethodName	|High|
FactoryMethodName	|High|
FieldName|MemberName|
InterfaceName	|TypeName|
MethodName	|MethodName|
<div style="word-wrap: break-word">ObjectOverrideMisspelledMethodName</div>|Low|Do we need it? We have EqualsHashCode that partially resolves the issue
PackageName	|EqualsHashCode|
PackageNameMatchesFilePath	|PackageDeclaration|
ParameterName	|ParameterName|
PropertyName	|MemberName|
VariableName	|	LocalVariableName|

CodeNark **Security**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
FileCreateTempFile	|High|
InsecureRandom	|High|
JavaIoPackageAccess	|High|
NonFinalPublicField	|High|
<div style="word-wrap: break-word">NonFinalSubclassOfSensitiveInterface</div>	|High|
ObjectFinalize	|High|
PublicFinalizeMethod	|High|
SystemExit	|High|
UnsafeArrayDeclaration	|High|

CodeNark **Serialization**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
<div style="word-wrap: break-word">EnumCustomSerializationIgnored</div>	|High|
<div style="word-wrap: break-word">SerialPersistentFields</div>	|High|
SerialVersionUID	|High|
<div style="word-wrap: break-word">SerializableClassMustDefineSerialVersionUID</div>	|High|

CodeNark **Size**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
AbcMetric |N/A|(Requires the GMetrics jar)	DEPRECATED	
ClassSize|Similar to FileLength|
CrapMetric|Low| (Requires the GMetrics jar and a Cobertura coverage file)	Hard to implement	
CyclomaticComplexity|Low| (Requires the GMetrics jar)	Hard to implement	
MethodCount|MethodCount|
MethodSize|MethodLength|
NestedBlock Depth|Nested\*|

CodeNark **Unnecessary**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
AddEmptyString	|N/A|It's OK in Java
<div style="word-wrap: break-word">ConsecutiveLiteralAppends</div>|N/A|It's OK in Java
<div style="word-wrap: break-word">ConsecutiveStringConcatenation</div>|N/A|It's OK in Java
<div style="word-wrap: break-word">UnnecessaryBigDecimalInstantiation</div>|N/A|	Groovy specific	
<div style="word-wrap: break-word">UnnecessaryBigIntegerInstantiation</div>|N/A|	Groovy specific	
<div style="word-wrap: break-word">UnnecessaryBooleanExpression</div>|Medium|Need to extend SimplifyBooleanExpression
<div style="word-wrap: break-word">UnnecessaryBooleanInstantiation</div>	|High|
<div style="word-wrap: break-word">UnnecessaryCallForLastElement</div>|N/A|	Groovy specific	
<div style="word-wrap: break-word">UnnecessaryCallToSubstring</div>	|Medium|
UnnecessaryCast	|High|
<div style="word-wrap: break-word">UnnecessaryCatchBlock</div>|Not planned|Is it really needed?
UnnecessaryCollectCall|N/A|Groovy specific	
<div style="word-wrap: break-word">UnnecessaryCollectionCall</div>|Not planned|	Is it really needed?
UnnecessaryConstructor	|High|Sevntu
<div style="word-wrap: break-word">UnnecessaryDefInFieldDeclaration</div>|N/A|	Groovy specific	
<div style="word-wrap: break-word">UnnecessaryDefInMethodDeclaration</div>|N/A|	Groovy specific	
<div style="word-wrap: break-word">UnnecessaryDefInVariableDeclaration</div>|N/A| Groovy specific	
UnnecessaryDotClass|N/A|Groovy specific	
UnnecessaryDoubleInstantiation	|High|
UnnecessaryElseStatement	|High|that refacrtoring is weird, as it should keep and return as last statement and keep IF-ELSE
<div style="word-wrap: break-word">UnnecessaryFinalOnPrivateMethod</div>	|High|
UnnecessaryFloatInstantiation	|High|
UnnecessaryGString|N/A|	Groovy specific	
UnnecessaryGetter|N/A|	Groovy specific	
UnnecessaryIfStatement	|High|
UnnecessaryInstanceOfCheck	|High|
<div style="word-wrap: break-word">UnnecessaryInstantiationToGetClass</div>	|High|
<div style="word-wrap: break-word">UnnecessaryIntegerInstantiation</div>	|High|
<div style="word-wrap: break-word">UnnecessaryLongInstantiation</div>	|High|
UnnecessaryModOne|Not planned|Is it needed?
UnnecessaryNullCheck|N/A|	Groovy specific	
<div style="word-wrap: break-word">UnnecessaryNullCheckBeforeInstanceOf</div>	|High|
<div style="word-wrap: break-word">UnnecessaryObjectReferences</div>|N/A|	Groovy specific	
<div style="word-wrap: break-word">UnnecessaryOverridingMethod</div>	|High|
<div style="word-wrap: break-word">UnnecessaryPackageReference</div>	|High|
<div style="word-wrap: break-word">UnnecessaryParenthesesForMethodCallWithClosure</div>|N/A|	Groovy specific	
<div style="word-wrap: break-word">UnnecessaryPublicModifier</div>|N/A|	Groovy specific	
<div style="word-wrap: break-word">UnnecessaryReturnKeyword</div>|N/A|	Groovy specific	
<div style="word-wrap: break-word">UnnecessarySafeNavigationOperator</div>|N/A|	Groovy specific	
UnnecessarySelfAssignment	|High|
UnnecessarySemicolon|N/A|	Groovy specific	
<div style="word-wrap: break-word">UnnecessaryStringInstantiation</div>	|High|
Unnecessary Substring|N/A|	Groovy specific	
<div style="word-wrap: break-word">UnnecessaryTernaryExpression</div>	|High|
UnnecessaryToString	|High|
<div style="word-wrap: break-word">UnnecessaryTransientModifier</div>	|High|

CodeNark **Unused**|CheckStyle <br> check or <br> implementation <br> priotiry|Comments
---|---|---
UnusedArray	|High|
UnusedMethodParameter	|High|
UnusedObject	|High|
UnusedPrivateField	|High|
UnusedPrivateMethod	|High|
<div style="word-wrap: break-word">UnusedPrivateMethodParameter</div>	|High|
UnusedVariable	|High|
