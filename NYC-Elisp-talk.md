#2012 ELisp NYC Talk -- What makes good (Elisp) Code?#

##Introduction##

Hi - 

Thanks again for coming and thanks to Anthony and Andrew for making this happen.

If you happened to be at the last talk I gave, I have made a couple of corrections and edits to the slides and talk text. Anthony has kindly made a video available. Down the line, I'll try to add annotations to that. 

There were some good questions and some tangents we didn't explore. It was not my intention to avoid answering questions, but since they were tangents we had to cut them off so as to be able finish prepared stuff. Some of the things I was thinking but dared not say lest they lead to further digressions, and corrections of some inaccuracies, will eventually be in the annotations.

## Characteristics of Good Code ##

On the LispNY mailing list I made a comment about comparing code from rms and esr. It was not my intent to denigrate esr the person or the work that he has done. But for a couple of reasons I want to substantiate what probably sounded as a flippant remark. Too often in the press for example we loose sight of facts and it becomes a matter of "he said"/"she said". So here I'd like to show you a little bit of code that was written by rms before we delve a little into some code written by esr.

And there is another reason for this. I read a lot of code and occasionally I come across really well-written code. Code by Greg Chaitin falls into this category. I think it useful to use good code as something to emulate and to keep in mind. Writing code can be an art and a craft. 

## Code from the Emacs ##

Here is some of the low-level buffer code from the Emacs source `buffer.c`. According to the copyright it was started 27 years ago, originally by rms. We'll look at the *function buffer-live-p()* . You will notice it and other functions in this file are generally pretty short. This is one characteristic of good code.

But there's something else I think cool. Although the code is written in C, in fact it reads pretty much like Emacs Lisp code. Notice that the function doesn't start out as others might have done in C: 

```C
Lisp_Object buffer-live-p(Lisp_Object object) { ...
   add_docstring("non nil if buffer OBJECT ...");
   ...
```

But rather:

```C
DEFUN("buffer-live-p", ... 1, 1, 0, doc: /* non-nil if buffer OBJECT has not been killed... */) 
(Lisp_Object object)
{
  return ((BUFFERP (object) && ! NILP (BVAR (XBUFFER (object), name)))
	  ? Qt : Qnil);
}
```

And this is another sign you sometimes see in good code. It creates its own little world.

<tt>DEFUN</tt> is a C macro which has to be used for C functions that are visible in Emacs Lisp. The "1, 1", has to do with indicating the minimum and maximum number of arguments. And there is a place for the document string which is a Emacs Lisp thing, but not a C thing. The macro makes it impossible to forget to include information about the minimum and maximum number of arguments or the docstring.

`Qt` is the same as `'t` and `Qnil` is the same as `nil`. `BUFFERP(object)` is roughly like Lisp `(bufferp object)`. Here is the code translated almost verbatim in Emacs Lisp:

```lisp
  (defun buffer-live-p (object)
  "Return non-nil if OBJECT is a buffer which has not been killed.
  Value is nil if OBJECT is not a buffer or if it has been killed."
    (if (and (bufferp object) (not (null (BVAR object name))))
        t 
      nil)
  )
```

`(BVAR object name)` is the only thing that can't be done in Emacs Lisp. `BVAR` extracts the "name" field of the Emacs Lisp structure "object". There are structs in Emacs Lisp, but object uses a custom built-in Emacs Lisp C structure which was around before structs were available in Emacs Lisp. The Emacs Lisp this code could be shortened a bit: 

```lisp
   (defun buffer-live-p (object)
   "Return non-nil if OBJECT is a buffer which has not been killed.
   Value is nil if OBJECT is not a buffer or if it has been killed."
    (and (bufferp object) (BVAR object name))
  )
```

but because C is not Lisp you have to do things more along the lines of the first way which isn't so bad. 

The above code comes from current Emacs sources. I went to the [old emacs archive site](ftp://ftp.gnu.org/old-gnu) to pull down the oldest version of Emacs I could find. It doesn't _have buffer-live-p()_, but all of the good qualities I mention are still there. Here is _buffer_list()_ some code from `buffer.c`: 

```lisp
   DEFUN ("buffer-list", Fbuffer_list, Sbuffer_list, 0, 0, 0,
         "Return a list of all buffers.")
      ()
   {
      return Fmapcar (Qcdr, Vbuffer_alist);
   }

We saw the Q prefix for "Quote" before. The F prefix means "function", an "V" prefix means "variable" .

Note that doc strings in the newer format are comments while in the older format they are strings just as it is in Emacs lisp.

And the next function after that *get-buffer()* is basically:

```lisp
      return Fcdr (Fassoc (name, Vbuffer_alist));
```

When I first looked at Ruby 1.8 core code, also written in C, I a  déjà vu moment with the first time I looked at Emacs Lisp code. (Ruby 1.9 like Emacs 24 code now has more contributors and so is a little messier.) But it also answered the question I had previously struggled with: "How is that Ruby code could be more powerful than Python but be written in half the number of lines of code?". Answer: Like Emacs Lisp it tries to get the primitives correct and tries to emulate the language it implements. When Matz says Ruby is partially borrowed from Lisp, this is one of the aspects that to me comes to mind.

To bring this back to Emacs Lisp rather than C, consider `simple.el` again from the earliest version of Emacs that is on the Internet 18.59. You will see there lots of short functions *fundamental-mode* , *eval-expression*, *count-lines-region*, *count-line*" and so on. 

Again, I use 18.59 because this is the most unambiguously rms code. Current versions of *simple.el* are well, not so simple.

So to sum up here. Lots of little functions. In a way this mirrors what I said last time about how I prefer lots of files with each file being short. 

In the last talk, I described how I do testing and how I link internal modules together. Later when I go into other details of the code you may find other customizations and conveniences to try to make the code  a friendlier environment for me to work in. 

Don't get me wrong: one does this *only* when one finds something lacking. If C had docstrings and a way to specify minimum and maximum arguments, I imagine rms would not have added as much mechanism here.

And if others have thoughts on how I can simplify my tests internal linking, and other things I'll mention I'm open replacing what I have.

## gud-def macro ##

Ok. So now to `gud.el`. And let's start with the one macro I came across there. One of the things gud.el has to do is translate Emacs commands into a specific command for a specific debugger. For example debuggers have a command to clear a breakpoint which sends a string to a real debugger. It might be "clear" as it is in gdb or "B" in the perl debugger, "db" in xdb (whatever that is). In order to do this gud uses a macro called gud-def(). Here is the definition for removing a breakpoint in gdb:

```lisp
  (gud-def gud-remove "clear %f:%l" "\C-d" "Remove breakpoint at current line")
```

which expands to:

```lisp
(progn
   (defalias gud-remove 
 (lambda (arg) '("Remove breakpoint at current line")
       (interactive "p")
       (if (not gud-running) (gud-call "clear %f:l" arg))))
   (local-set-key "\C-c\C-d" 'gud-remove)
   (global-set-key (vconcat gud-key-prefix "\C-d") 'gud-remove))
```

But it isn't clear to me that the above couldn't have been done inside a regular function. Using macros when they are not needed is not a good idea as it may lead to unnecessary complication.

Now we consider more evil stuff. Consider variables *gud-last-frame* and *gud-last-last-frame* : 

```lisp
;; Where gud-display-frame should put the debugging arrow; a cons of
;; (filename . line-number).  This is set by the marker-filter, which scans
;; the debugger's output for indications of the current program counter.
(defvar gud-last-frame nil)

;; Used by gud-refresh, which should cause gud-display-frame to redisplay
;; the last frame, even if it's been called before and gud-last-frame has
;; been set to nil.
(defvar gud-last-last-frame nil)
```

Let's leave aside the fact that those comments aren't part of the doc-string for the variable. That is probably just a reflection of this being old and unmaintained code. Elsehwere you'll see a reference in comments to gud-tag-frame which doesn't exist.

Weird, if not incorrect is the suggestion that a file and line number is the same as the current program counter. And using "frame" for "file and line number" is a bit of an exaggeration. It is something I have found in other esr code. 

Yes, "frame" can be a programming-language term to refer to a place during execution. That kind of object does contains a location which includes a file name and line number. But often programming frames have more information, such a program counter, pointer to the parent frame, and access to the evaluation environment. In programming languages which provide limited access to a frame such Python and Perl, the frame also holds the name of the function you are inside. gud's definition of "frame" is a pale imitation of what programming language frames typically hold.

Finally, "frame" in Emacs came to means something else. This wasn't strictly esr's fault other than selecting a vague name. But a better term I think would have been "location"; that's what I use in emacs-dbgr. Code written by rms generally doesn't have either the over-exaggeration, ambiguity or weakness of thinking that you have here. 

Let's get back to what is needed. There is the location as reported by the debugger, and then gud needs to find a corresponding location in a buffer. But "marks" are what Emacs generally uses for locations. And although a cons node may fit two items like file and line number, one is now boxed. Suppose I want to later add in a column number? I then go to a list? Ok, but then I'd have to change a code with:

```lisp
    (cdr gud-last-frame)
```

to:

```lisp
    (cddr gud-last-frame).
```

If I encapsulated this in accessors no change is needed in filename extraction.

Compare with what the struct is use for location. (From dbgr/commmon/loc.el): 

```lisp
(defstruct dbgr-loc
"Our own location type. Even though a mark contains a
file-name (via a buffer) and a line number (via an offset), we
want to save the values that were seen/requested originally."
   num           ;; If there is a number such as a breakpoint or frame
                 ;; number associated with this location this is set.
                 ;; Nil otherwise.
   filename  
   line-number
   column-number ;; Column offset within line
   marker        ;; Position in source code
   cmd-marker    ;; Position in command process buffer
)
```

By making the distinction between the debugger's way of reporting a location from Emacs', the two don't actually have to have the same line number. When the buffer is edited the location automatically adjusted by Emacs.

Another problem with variables *gud-last-frame* and *gud-last-last-frame* is that these are global variables. Even though Emacs can debug lots of buffers and run lots of processes, you can't debug more than one program at a time. Perhaps this is not a *serious * limitation, but it is an *unnecessary* limitation. And it is one that folks have observed several times and noted as undesirable. 

The solution for this is actually very simple: make the variable buffer-local to the process that is running the debugger. 
As for *gud-last-last-frame* , just the name should be a hack warning. In emacs-dbgr I've not had the need to use this; I suspect that this is a weakness of the overall logic.

In *emacs-dbgr) I have a circular queue or a "ring" of positions which I use for allowing one to review the most recent positions stopped at. 

## Elisp Structure Issues ##

There are a few Common-Lisp structures in my code. Common Lisp allows one to provide a print hook for each structure, but Emacs Lisp doesn't support this. So I have written custom "describe" methods. Here is the one for the command buffer. [do that] Here is the one for a source buffer <em>do that</em>.

One last thing that bothered me when using structures is the awkwardness in access. We saw the description of a debugger information put in a command buffer. 

```lisp
(defstruct dbgr-cmdbuf-info
   bp-list ...
  ..)
```

To retrieve the value of the bp-list field of variable dbgr-srcbuf-info, one uses:

```
(dbgr-cmdbuf-info-bp-list dbgr-cmdbuf-info)
```

To me the field the "bp-list" aspect is camouflaged by the dash that comes before. And that is an awful lot of verbiage. To set the *bp-list* field even more verbiage is needed. 

But the only variable that is a *dbgr-cmdbuf-info* struct is a variable called *dbgr-cmdbuf-info* , an Emacs buffer-local variable. So right now I have instead:

```lisp
(dbgr-sget 'cmdbuf-info 'bp)
```

where `dbgr-sget` is a macro. 

## Adding a new debugger ##

I was going to show how to add a new debugger. I like the idea of having a debugger added in honor of this presentation. So I tried adding the stock Python debugger pdb. This was a pretty good choice since pdb deviates a little more from gdb-like things than my versions of the Python debuggers. And I'm not as familiar with it.

Overall I was pretty pleased with how quickly I hammered this out. I was also pleased by how I could take existing tests and customize that for the pdb strings and behavior I am and see that this automatically checks out properly. However there was a little bit of automake and configure boilerplate that is not of much interest. I then considered doing what they do in cooking shows where the beginning steps in are done in basting a turkey. And then skip to another turkey that has been already basted for several hours, which is ready to have the final garnish put on. But I'm probably too much of a turkey to pull it off. So I'll stop here and take comments and questions. 
