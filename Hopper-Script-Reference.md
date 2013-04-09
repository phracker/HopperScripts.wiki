<html><head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
  <meta http-equiv="Content-Style-Type" content="text/css">
  <title></title>
  <meta name="Generator" content="Cocoa HTML Writer">
  <meta name="CocoaVersion" content="1138.51">
  <style type="text/css">
    p.p1 {margin: 0.0px 0.0px 14.0px 0.0px; font: 15.0px 'Lucida Grande'}
    p.p2 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Lucida Grande'; color: #0000ee}
    p.p3 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Lucida Grande'; min-height: 16.0px}
    p.p4 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Lucida Grande'}
    p.p5 {margin: 0.0px 0.0px 0.0px 0.0px; font: 19.0px 'Lucida Grande'; background-color: #ddddee}
    p.p6 {margin: 0.0px 0.0px 0.0px 0.0px; font: 15.0px 'Lucida Grande'}
    p.p7 {margin: 0.0px 0.0px 0.0px 0.0px; font: 17.0px 'Lucida Grande'; background-color: #ddddee}
    p.p8 {margin: 0.0px 0.0px 0.0px 0.0px; font: 15.0px 'Courier New'; background-color: #ddddee}
    p.p9 {margin: 0.0px 0.0px 0.0px 0.0px; font: 16.0px 'Lucida Grande'}
    p.p10 {margin: 0.0px 0.0px 0.0px 0.0px; font: 15.0px 'Lucida Grande'; min-height: 18.0px}
    span.s1 {color: #0000ee}
    span.s2 {color: #000000}
    span.s3 {text-decoration: underline}
    span.s4 {text-decoration: underline ; color: #0000ee}
    p.head {font-weight: bold}
    table.t1 {border-style: solid; border-width: 1.0px 1.0px 1.0px 1.0px; border-color: #808080 #808080 #808080 #808080}
    td.td1 {width: 233.0px; margin: 0.5px 0.5px 0.5px 0.5px; border-style: solid; border-width: 1.0px 1.0px 1.0px 1.0px; border-color: #808080 #808080 #808080 #808080; padding: 1.0px 1.0px 1.0px 1.0px}
    td.td2 {width: 429.0px; margin: 0.5px 0.5px 0.5px 0.5px; border-style: solid; border-width: 1.0px 1.0px 1.0px 1.0px; border-color: #808080 #808080 #808080 #808080; padding: 1.0px 1.0px 1.0px 1.0px}
  </style>
</head>
<body>
<p class="p1">You will find here all the public classes and methods that you can use to script Hopper with the Python language. <br>
Before using the scripting capabilities of Hopper, you have to understand how Hopper considers its documents. The main idea is that a document is a set of segments, each of them containing typed bytes. Indeed, let's consider a standard MachO file. It will contains at least one segment of code (usually named TEXT) containing many bytes. Hopper attach some information to each bytes of each segments. At the loading time, all bytes are set to the type <b>TYPE_UNDEFINED</b>. Then, starting from the entry point, Hopper will starts to set the type for some of them to <b>TYPE_CODE</b>, following the program control flow. When an instruction needs more than one byte, Hopper will set the type of the first byte to <b>TYPE_CODE</b>, and the following bytes to the <b>TYPE_NEXT</b> type. <br>
Using the Python, you'll be able to manipulate the segments of disassembled files, retrieving information on bytes types, write or read data, change or create name of labels, etc... You'll usually starts at retrieving the current document, using the static method <b>Document.getCurrentDocument()</b>.<br>
<br>
I tried to named the functions in a way that makes it easy to find them. Fell free to contact me if something seems difficult to achieve, or if you have any suggestion. My e-mail address is <a href="mailto:bsr43@free.fr?subject=Hopper%20Script:%20help%20needed"><span class="s1">bsr43@free.fr</span></a>.</p>
<p class="p1">Please note that you can use either, the integrated (very) light Python editor, or use a more convenient editor (like the insanely great TextMate editor). To use your own editor, simply click on the wheel, underneath the scripts list. This will open a Finder window where all scripts are. When you add, remove or edit files of this directory, Hopper automatically detects it.</p>
<table cellspacing="0" cellpadding="0" class="t1">
  <tbody>
    <tr>
      <td valign="top" class="td1">
        <p class="head"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3"><h2>Class Instruction</h2></span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getArchitecture</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getArgumentCount</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getFormattedArgument</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getInstructionLength</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getInstructionString</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getRawArgument</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">isAConditionalJump</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">isAnInconditionalJump</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">stringForArchitecture</span></p>
        <p class="p3"><br></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3"><h2>Class Segment</h2></span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">disassembleWholeSegment</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getCommentAtAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getFileOffset</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getFileOffsetForAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getInlineCommentAtAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getInstructionAtAddress</span></p>
        <p class="p4">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="s4">getLength</span></p>
        <p class="p4">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="s4">getName</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getNameAtAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getNextAddressWithType</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getReferencesOfAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getStartingAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getTypeAtAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">isThumbAtAddress</span></p>
        <p class="p4">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="s4">markAsCode</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">markAsDataByteArray</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">markAsDataIntArray</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">markAsDataShortArray</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">markAsProcedure</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">markAsUndefined</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">markRangeAsUndefined</span></p>
        <p class="p4">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="s4">readByte</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">setARMModeAtAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">setCommentAtAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">setInlineCommentAtAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">setNameAtAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">setThumbModeAtAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">setTypeAtAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">stringForType</span></p>
        <p class="p4">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="s4">writeByte</span></p>
        <p class="p3"><br></p>
        <p class="head"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3"><h2>Class Document</h2></span></p>
        <p class="p4">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="s4">ask</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getCurrentAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getCurrentColumn</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getCurrentDocument</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getCurrentSegment</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getCurrentSegmentIndex</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getEntryPoint</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getHighlightedWord</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getNameAtAddress</span></p>
        <p class="p4">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="s4">getSegment</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getSegmentAtAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getSegmentCount</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getSegmentIndexAtAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">getSelectionAddressRange</span></p>
        <p class="p4">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="s4">is64Bits</span></p>
        <p class="p4">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="s4">log</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">moveCursorAtAddress</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">moveCursorAtEntryPoint</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">refreshView</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">selectAddressRange</span></p>
        <p class="p2"><span class="s2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span class="s3">setNameAtAddress</span></p>
        <p class="p3"><br></p>
      </td>
      <td valign="top" class="td2">
        <h2><p class="head">Class Instruction</p></h2>
        <p class="p6">This class reprents a disassembled instruction. The class defines some constants, like <b>ARCHITECTURE_UNKNOWN</b>, <b>ARCHITECTURE_i386</b> and <b>ARCHITECTURE_X86_64</b></p>
        <p class="p7"><b>stringForArchitecture(t)</b></p>
        <p class="p8"><i>[static]</i></p>
        <p class="p9">Helper method that converts one of the architecture value (<b>ARCHITECTURE_UNKNOWN</b>, <b>ARCHITECTURE_i386</b>, <b>ARCHITECTURE_X86_64</b>, <b>ARCHITECTURE_ARM</b> or <b>ARCHITECTURE_ARM_THUMB</b>) to a string value.</p>
        <p class="p7"><b>getArchitecture()</b></p>
        <p class="p9">Returns the architecture.</p>
        <p class="p7"><b>getInstructionString()</b></p>
        <p class="p9">Return a strings representing the instruction.</p>
        <p class="p7"><b>getArgumentCount()</b></p>
        <p class="p9">Returns the number of argument.</p>
        <p class="p7"><b>getRawArgument(index)</b></p>
        <p class="p9">Returns the instruction argument, identified by an index. The argument is not modified by Hopper, and represents the raw ASM argument.</p>
        <p class="p7"><b>getFormattedArgument(index)</b></p>
        <p class="p9">Returns the instruction argument, identified by an index. The argument may have been modified according to the user, or by Hopper if a specific pattern has been detected.</p>
        <p class="p7"><b>isAnInconditionalJump()</b></p>
        <p class="p9">Returns True if the instruction represents an inconditional jump.</p>
        <p class="p7"><b>isAConditionalJump()</b></p>
        <p class="p9">Returns True if the instruction represents a conditional jump.</p>
        <p class="p7"><b>getInstructionLength()</b></p>
        <p class="p9">Returns the instruction length in byte.</p>
        <h2><p class="p5">Class Segment</p></h2>
        <p class="p6">This class represents a segment of a disassembled file. The class defines some values that are used as the type of bytes of the disassembled file.</p>
        <p class="p6">&nbsp;&nbsp;&nbsp;&nbsp;<b>TYPE_UNDEFINED</b> : an undefined byte</p>
        <p class="p6">&nbsp;&nbsp;&nbsp;&nbsp;<b>TYPE_NEXT</b> : a byte that is part of a larger data type (ex, the second byte of a 4 bytes integer...)</p>
        <p class="p6">&nbsp;&nbsp;&nbsp;&nbsp;<b>TYPE_BYTE</b> : an integer of a single byte</p>
        <p class="p6">&nbsp;&nbsp;&nbsp;&nbsp;<b>TYPE_SHORT</b> : an integer of 2 bytes</p>
        <p class="p6">&nbsp;&nbsp;&nbsp;&nbsp;<b>TYPE_INT</b> : an integer of 4 bytes</p>
        <p class="p6">&nbsp;&nbsp;&nbsp;&nbsp;<b>TYPE_LONG</b> : an integer of 8 bytes</p>
        <p class="p6">&nbsp;&nbsp;&nbsp;&nbsp;<b>TYPE_ASCII</b> : an ASCII string</p>
        <p class="p6">&nbsp;&nbsp;&nbsp;&nbsp;<b>TYPE_CODE</b> : an instruction</p>
        <p class="p6">&nbsp;&nbsp;&nbsp;&nbsp;<b>TYPE_PROCEDURE</b> : a procedure</p>
        <p class="p10"><br></p>
        <p class="p6">The class defines the constant <b>BAD_ADDRESS</b> that is returned by some methods when the requested information is incorrect.</p>
        <p class="p7"><b>stringForType(t)</b></p>
        <p class="p8"><i>[static]</i></p>
        <p class="p9">Helper method that converts one of the type value (<b>TYPE_UNDEFINED</b>, <b>TYPE_NEXT</b>, ...) to a string value.</p>
        <p class="p7"><b>getName()</b></p>
        <p class="p9">Returns the name of the segment.</p>
        <p class="p7"><b>getStartingAddress()</b></p>
        <p class="p9">Returns the starting address of the segment.</p>
        <p class="p7"><b>getLength()</b></p>
        <p class="p9">Returns the length, in bytes, of the segment.</p>
        <p class="p7"><b>getFileOffset()</b></p>
        <p class="p9">Returns the file offset of the beginning of the segment.</p>
        <p class="p7"><b>getFileOffsetForAddress(addr)</b></p>
        <p class="p9">Returns the file offset of a particular address.</p>
        <p class="p7"><b>readByte(addr)</b></p>
        <p class="p9">Read a byte at a given address. Returns 0 if the byte is read outside of the segment.</p>
        <p class="p7"><b>writeByte(addr,value)</b></p>
        <p class="p9">Write a byte at a given address. Return True if the writting has succeed.</p>
        <p class="p7"><b>markAsUndefined(addr)</b></p>
        <p class="p9">Mark the address as being undefined.</p>
        <p class="p7"><b>markRangeAsUndefined(addr,length)</b></p>
        <p class="p9">Mark the address range as being undefined.</p>
        <p class="p7"><b>markAsCode(addr)</b></p>
        <p class="p9">Mark the address as being code.</p>
        <p class="p7"><b>markAsProcedure(addr)</b></p>
        <p class="p9">Mark the address as being a procedure.</p>
        <p class="p7"><b>markAsDataByteArray(addr,count)</b></p>
        <p class="p9">Mark the address as being byte array.</p>
        <p class="p7"><b>markAsDataShortArray(addr,count)</b></p>
        <p class="p9">Mark the address as being a short array.</p>
        <p class="p7"><b>markAsDataIntArray(addr,count)</b></p>
        <p class="p9">Mark the address as being an int array.</p>
        <p class="p7"><b>isThumbAtAddress(addr)</b></p>
        <p class="p9">Returns True is instruction at address addr is ARM Thumb mode.</p>
        <p class="p7"><b>setThumbModeAtAddress(addr)</b></p>
        <p class="p9">Set the Thumb mode at the given address.</p>
        <p class="p7"><b>setARMModeAtAddress(addr)</b></p>
        <p class="p9">Set the ARM mode at the given address.</p>
        <p class="p7"><b>getTypeAtAddress(addr)</b></p>
        <p class="p9">Returns the type of the byte at a given address. The type can be <b>TYPE_UNDEFINED</b>, <b>TYPE_NEXT</b>, <b>TYPE_BYTE</b>, <b>TYPE_SHORT</b>, <b>TYPE_INT</b>, <b>TYPE_LONG</b>, <b>TYPE_ASCII</b>, <b>TYPE_CODE</b> or <b>TYPE_PROCEDURE</b>. The method will returns -1 if the address is outside the segment.</p>
        <p class="p7"><b>setTypeAtAddress(addr,length,typeValue)</b></p>
        <p class="p9">Set the type of a byte range. The type must be <b>TYPE_UNDEFINED</b>, <b>TYPE_BYTE</b>, <b>TYPE_SHORT</b>, <b>TYPE_INT</b>, <b>TYPE_LONG</b> or <b>TYPE_ASCII</b>.</p>
        <p class="p7"><b>getNextAddressWithType(addr,typeValue)</b></p>
        <p class="p9">Returns the next address of a given type. The search begins at the given address, so the returned value can be the given address itself. If no address are found, the returned value is <b>BAD_ADDRESS</b>.</p>
        <p class="p7"><b>disassembleWholeSegment()</b></p>
        <p class="p9">Disassemble the whole segment.</p>
        <p class="p7"><b>setNameAtAddress(addr,name)</b></p>
        <p class="p9">Set the label name at a given address.</p>
        <p class="p7"><b>getNameAtAddress(addr)</b></p>
        <p class="p9">Get the label name at a given address.</p>
        <p class="p7"><b>getCommentAtAddress(addr)</b></p>
        <p class="p9">Get the prefix comment at a given address.</p>
        <p class="p7"><b>setCommentAtAddress(addr,comment)</b></p>
        <p class="p9">Set the prefix comment at a given address.</p>
        <p class="p7"><b>getInlineCommentAtAddress(addr)</b></p>
        <p class="p9">Get the inline comment at a given address.</p>
        <p class="p7"><b>setInlineCommentAtAddress(addr,comment)</b></p>
        <p class="p9">Set the inline comment at a given address.</p>
        <p class="p7"><b>getInstructionAtAddress(addr)</b></p>
        <p class="p9">Get the disassembled instruction at a given address.</p>
        <p class="p7"><b>getReferencesOfAddress(addr)</b></p>
        <p class="p9">Get the list of address that reference a given address.</p>
       <h2><p class="p5">Class Document</p></h2>
        <p class="p6">This class represents the disassembled document. A document is a set of segments.</p>
        <p class="p7"><b>getCurrentDocument()</b></p>
        <p class="p8"><i>[static]</i></p>
        <p class="p9">Returns the current document.</p>
        <p class="p7"><b>ask(msg)</b></p>
        <p class="p8"><i>[static]</i></p>
        <p class="p9">Open a window containing a text field, and wait for the user to give a string value. Returns the string, or returns None if the Cancel button is hit.</p>
        <p class="p7"><b>log(msg)</b></p>
        <p class="p9">Display a string message into the log window of the document.</p>
        <p class="p7"><b>getSegmentCount()</b></p>
        <p class="p9">Returns the number of segment the document contains.</p>
        <p class="p7"><b>getSegment(index)</b></p>
        <p class="p9">Returns a segment by index. The returned object is an instance of the Segment class. If the index of not in the range [0;count[, the function returns None.</p>
        <p class="p7"><b>getCurrentColumn()</b></p>
        <p class="p9">Returns the column where the cursor currently is.</p>
        <p class="p7"><b>getSegmentIndexAtAddress(addr)</b></p>
        <p class="p9">Returns the segment index for a particular address.</p>
        <p class="p7"><b>getSegmentAtAddress(addr)</b></p>
        <p class="p9">Returns the segment for a particular address.</p>
        <p class="p7"><b>getCurrentSegmentIndex()</b></p>
        <p class="p9">Returns the segment index where the cursor is. Returns -1 if the current segment cannot be located.</p>
        <p class="p7"><b>getCurrentSegment()</b></p>
        <p class="p9">Returns the segment where the cursor is. Returns None if the current segment cannot be located.</p>
        <p class="p7"><b>getCurrentAddress()</b></p>
        <p class="p9">Returns the address where the cursor currently is.</p>
        <p class="p7"><b>getSelectionAddressRange()</b></p>
        <p class="p9">Returns a list, containing two addresses. Those address represents the range of bytes covered by the selection.</p>
        <p class="p7"><b>moveCursorAtAddress(addr)</b></p>
        <p class="p9">Move the cursor at a given address.</p>
        <p class="p7"><b>selectAddressRange(addrRange)</b></p>
        <p class="p9">Select a range of byte. The awaited argument is a list containing exactly two address.</p>
        <p class="p7"><b>is64Bits()</b></p>
        <p class="p9">Returns True if the disassembled document is interpreted as a 64 bits binary.</p>
        <p class="p7"><b>getEntryPoint()</b></p>
        <p class="p9">Returns the entry point of the document.</p>
        <p class="p7"><b>moveCursorAtEntryPoint()</b></p>
        <p class="p9">Move the cursor at the entry point.</p>
        <p class="p7"><b>getHighlightedWord()</b></p>
        <p class="p9">Returns the word that is currently highlighted in the assembly view.</p>
        <p class="p7"><b>setNameAtAddress(addr,name)</b></p>
        <p class="p9">Set the label name at a given address.</p>
        <p class="p7"><b>getNameAtAddress(addr)</b></p>
        <p class="p9">Get the label name at a given address.</p>
        <p class="p7"><b>refreshView()</b></p>
        <p class="p9">Force the assembly view to be refresh.</p>
      </td>
    </tr>
  </tbody>
</table>


</body></html>