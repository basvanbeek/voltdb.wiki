# When NOT to implement a new SQL function

The first step to implementing a new SQL function is validating that it really is an unimplemented SQL function. Try using your function in an ad hoc query and note the returned error message.

In particular, if the function you are defining is the VoltDB re-implementation of a SQL function already supported by HSQL, you should determine whether HSQL implements it as a "native" SQL function (like "SUBSTRING" ) or as an "alias" to some differently named native SQL function (like "SUBSTR" for "SUBSTRING"). If you try to invoke some function "X" and get an error that function "Y" is not implemented, you will probably not get any benefit from implementing "X" in VoltDB. You will usually be better off implementing function "Y" according to its HSQL definition, at which point, the implementation of function "X" will be provided "for free".  It is also possible to divorce an alias like "X" from its native implementation "Y" to implement "X" separately as a first-class SQL function in VoltDB, especially if "X" has default arguments, allowing it to have a more optimal implementation than just passing those arguments explicitly to "Y" – but that process is beyond the scope of this document.

If the function you are defining is new to HSQL, you are likely to get a more obscure error message about schema permissions – HSQL assumes that the function exists, but you just aren't allowed to see it. Testing in this case confirms that your new function is not a reserved HSQL keyword – in which case would likely to get some other syntax error – and the instructions here for implementing a non-reserved-word function may not suffice).  For safety, compare the error message you get from invoking your not-yet-implemented function to the error message you get from some at-least-as-unlikely function name like ""I_KNOW_THIS_IS_NOT_A_RESERVED_WORD" in its place.

# How to add a new SQL function implementation (overview)

Each new SQL function (i.e. each function callable from within a SQL statement – except for aliases) must have an associated "funcType" value which is a unique function ID number associated with it (specifically, with its name and possibly with its number and types of arguments) in the HSQL parser.

For most functions currently supported in HSQL, the funcType value has already been defined as a constant either in class FunctionSQL (for standard SQL functions and HSQL proprietary functions) or, more rarely, in FunctionCustom (for JDBC "Open Group" standard functions).  For convenience, definitions for each of these pre-existing "funcType" values have been ported to the C++ file src/ee/expressions/functionexpression.cpp for potential use in identifying ("registering") their VoltDB C++ implementations.  Similar constants are also defined there that represent pseudo-"funcTypes" that were added by VoltDB to the FunctionSQL or FunctionCustom classes or to the FunctionForVoltDB class that introduces VoltDB-specific functions. All new funcTypes must be somehow exported from the FunctionSQL.getVoltXML method.

Functions supported by HSQL but not yet implemented in VoltDB have been explicitly disabled in these parser classes when parsing for VoltDB, so that VoltDB users can be warned away from using them. To implement such a function in VoltDB, its "safety" must be disabled so that it is allowed to export its unique funcType identifier to VoltDB.

Naturally, each SQL function will require a C++ function implementation. This is slightly complicated by the requirement to use consistent generic calling conventions based on VoltDB's NValue class.

Functions not formerly supported by HSQL require some additional effort in the FunctionForVoltDB.java code that helps to parse the SQL statements.

All new functions should be tested for functionality and for type-safety. Testing should include ee-level C++ unit testing as well as SQL-statement-level testing.

# Adding function implementations in C++

In src/ee/expressions/functionexpression.cpp,

@ about line 120, in namespace voltdb {

Implement your function as an explicit instantiation of one of:

- the NValue NValue::callUnary() member function template for single-argument functions   
- the NValue NValue::callConstant() static member function template for no-argument "system" functions   
- the NValue NValue::call(const std::vector<NValue>& arguments) static member function template for multi-argument functions

Using existing instantiations like the one shown below (copied from functionexpression.cpp) and/or like the non-template member functions of NValue in NValue.hpp to learn from and build on, implement your own function.

As shown, your function must assume NValue-typed inputs and an NValue-typed return value.

Try to avoid explicit and/or expensive runtime type-checking in favor of letting the parser and planner ensure argument and return type safety.

To keep this C++ module's size from growing beyond reason, consider implementing sets of related functions in a separate header file #included from this file.

    /** Implement a forced SQL ERROR function (for test and example purposes) for either integer or string types.
        It uses the unique funcType value FUNC_VOLT_SQL_ERROR defined in this file to identify itself with the function
        supported by the parser.  **/
    template<> inline NValue NValue::callUnary<FUNC_VOLT_SQL_ERROR>() const {
        int64_t intValue = -1;
        char buffer[1024];
        const char* msgcode;
        const char* msgtext;
        const ValueType type = getValueType();
        if (type == VALUE_TYPE_VARCHAR) {
            const int32_t valueLength = getObjectLength();
            const char *valueChars = reinterpret_cast<char*>(getObjectValue());
            snprintf(buffer, std::min((int32_t)sizeof(buffer), valueLength+1), "%s", valueChars);
            msgcode = SQLException::nonspecific_error_code_for_error_forced_by_user;
            msgtext = buffer;
        } else {
            intValue = castAsBigIntAndGetValue(); // let cast throw if invalid
            snprintf(buffer, sizeof(buffer), "%05ld", (long) intValue);
            msgcode = buffer;
            msgtext = SQLException::specific_error_specified_by_user;
        }
        if (intValue != 0) {
            throw SQLException(msgcode, msgtext);
        }
        return *this;
    }

    /** implement the 2-argument forced SQL ERROR function (for test and example purposes) */
    template<> inline NValue NValue::call<FUNC_VOLT_SQL_ERROR>(const std::vector<NValue>& arguments) {
        assert(arguments.size() == 2);
        int64_t intValue = -1;
        char buffer[1024];
        char buffer2[1024];
        const char* msgcode;
        const char* msgtext;
        const NValue& codeArg = arguments[0];
        if (codeArg.isNull()) {
            msgcode = SQLException::nonspecific_error_code_for_error_forced_by_user;
        } else {
            intValue = codeArg.castAsBigIntAndGetValue(); // let cast throw if invalid
            snprintf(buffer, sizeof(buffer), "%05ld", (long) intValue);
            msgcode = buffer;
        }
        const NValue& strValue = arguments[1];
        if (strValue.isNull()) {
            msgtext = "";
        } else {
            if (strValue.getValueType() != VALUE_TYPE_VARCHAR) {
                throwCastSQLException (strValue.getValueType(), VALUE_TYPE_VARCHAR);
            }
            const int32_t valueLength = strValue.getObjectLength();
            char *valueChars = reinterpret_cast<char*>(strValue.getObjectValue());
            snprintf(buffer2, std::min((int32_t)sizeof(buffer2), valueLength+1), "%s", valueChars);
            msgtext = buffer2;
        }
        if (intValue != 0) {
            throw SQLException(msgcode, msgtext);
        }
        return codeArg;
    }

Also, in src/ee/expressions/functionexpression.cpp,

@ around line 200, in ExpressionUtil::functionFactory(ExpressionType et, const std::vector<AbstractExpression>...

    //
        case 1:
            if (et == FUNC_ABS) {
                ret = new UnaryFunctionExpression<FUNC_ABS>((*arguments)0);
    ...
        default:
    ...
            } else if (et == FUNC_SUBSTRING_FROM) {
                ret = new GeneralFunctionExpression<FUNC_SUBSTRING_FROM>(*arguments);
            } else if (et == FUNC_SUBSTRING) {
                ret = new GeneralFunctionExpression<FUNC_SUBSTRING>(*arguments);

establish an association between your funcType value and its implementation by adding an "else if" clause following the pattern above. Each clause should instantiate the templated FunctionExpression class that matches your function's implementation:

- new ConstantFunctionExpression<FUNC_...> for a no-argument function (example not shown)
- new UnaryFunctionExpression<FUNC_...> for a one-argument function
- new GeneralFunctionExpression<FUNC_...> for a multi-argument function

# Are we there yet?

If the function you are defining is the VoltDB re-implementation of a standard SQL function already supported by HSQL, you simply need to switch off the "safety" that is keeping its fncType from being passed to VoltDB. This can be found in the FunctionSQL constructor, the FunctionCustom constructor, or the FunctionCustom factory method. It takes the form of an assignment to the voltDisabled property inside a switch case specific to your function's funcType value. Simply remove the assignment to voltDisabled for that case – and NO OTHERS – be careful to watch for fall-through cases handling other functions/funcTypes. Then you're all done except for the testing/debugging.

If the function you are defining is new to HSQL, HSQL parser support must be explicitly configured.

# Configure HSQL parser support for VoltDB-only functions

In src/hsqldb19b3/org/hsqldb_voltpatches/FunctionForVoltDB.java

@ about line 80 in and before the initialization of private static final FunctionId[] instances = {

    //
            private static final int FUNC_VOLT_SQL_ERROR = 20000;
            private static final FunctionId[] instances = {
                new FunctionId("sql_error", null, FUNC_VOLT_SQL_ERROR, 0, new Type[] { null, Type.SQL_VARCHAR }, new short[] { Tokens.OPENBRACKET, Tokens.QUESTION, Tokens.X_OPTION, 2, Tokens.COMMA, Tokens.QUESTION, Tokens.CLOSEBRACKET }),
            };

add another private static final int FUNC_VOLT_... to hold your new unique funcType value (pick a "random" unique value between 20000 and 30000) and a FunctionId instantiation for your function that uses that value, according to this pattern. You will need to provide the following arguments:

    the function's lower-case name (the parser is not case sensitive)
    an HSQL type identifier (for example, Type.SQL_VARCHAR_DEFAULT or Type.SQL_BIGINT) for the function's return type, or null if it follows one of its arguments' type
    the static constant representing your unique funcType number – a random number between 20000 and 30000
    the 0-based number of your function's parameter argument that determines the return type, if there is one (or -1 if you specified a fixed return type)
    a vector of shorts representing the function's parser signature. The parser signature typically:
        starts with Tokens.OPENBRACKET,
        ends with Tokens.CLOSEBRACKET,
        contains a Tokens.QUESTION for each runtime argument to your function
        separates these arguments with Tokens.COMMA
        optionally marks arguments or ranges of arguments as optional by preceding them with Tokens.X_OPTION followed by a number, which is the number of following parser Tokens to consider optional – these counts will typically include leading Tokens.COMMA separators.

The parser tokens vector is actually more complex and expressive than this, supporting keyword constants and keyword-prefixed arguments but these are rarely needed in new functions. See src/hsqldb19b3/org/hsqldb_voltpatches/FunctionSQL.java for more advanced examples.

# Add HSQL type-check support

Also in src/hsqldb19b3/org/hsqldb_voltpatches/FunctionForVoltDB.java

 TBI (To Be Implemented).

@ about line ???

configure type-checking (actually, this should be data-driven from the FunctionId).

# There will be a test.

Finally, in tests/frontend/org/voltdb/regressionsuites/TestFunctionsSuite.java

in class TestFunctionsSuite extends RegressionSuite {

add a test... function that exercises your new SQL function at least in an Ad Hoc context.

If your function is not supported by the HSQL backend, you will not be able to use the HSQL implementation as a regression baseline, limiting the usefulness of TestFunctionsSuite.

For such cases, extend TestFunctionsForVoltDBSuite.java instead.  It works much like TestFunctionsSuite but does not configure an HSQL backend – it just exercises different VoltDB server configurations. The alternative would be to re-implement your function in java for the HSQL backend executor. That development process is not yet documented.

