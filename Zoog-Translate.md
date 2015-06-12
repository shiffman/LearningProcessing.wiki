
<section data-type="sect1" id="translation">
<h1>Translation</h1>

<p>Examining <a href="#interactive_zoog" data-type="xref">#interactive_zoog</a> more closely, you might notice that all shapes are drawn relative to the point (zoogX,zoogX).  Zoog's body is drawn directly at (zoogX,zoogY), Zoog's head is draw a bit higher up at (zoogX,zoogY-30), and the eyes a little bit to the right and left of Zoog's center.  If zoogX and zoogY were equal to zero, where would Zoog appear?  The top left of the window! You can see an example of this by removing <code>zoogX</code> and <code>zoogY</code> from the sketch and draw Zoog relative to (0,0). (Color functions like <code>stroke()</code> and <code>fill()</code> have been removed for simplicity.)</p>

<figure class="float-right" id="fig_04_10_zoog_zero_zero"><img alt="Image" src="images/fig_04_10_zoog_zero_zero.png"/>
<figcaption>Zoog's center is at (0,0).</figcaption>
</figure>

<pre data-type="programlisting">
// Draw Zoog's body
rect(0, 0, 20, 100);<span class="callout-bubble width-5">Each line of code sets coordinates relative to 0,0 and no longer includes <code>zoogX</code> and <code>zoogY</code>.</span>

// Draw Zoog's head
ellipse(0, -30, 60, 60);

// Draw Zoog's eyes
ellipse(-19, -30, 16, 32);
ellipse( 19, -30, 16, 32);

// Draw Zoog's legs
stroke(0);
line(-10, 50, -20, 60);
line( 10, 50,  20, 60);
</pre>

<p>If you run the above code you'd see a partial Zoog in the top left as depicted in <a href="#fig_04_10_zoog_zero_zero" data-type="xref">#fig_03_10_zoog_zero_zero</a>. Another technique for moving Zoog (instead of adding <code>zoogX</code> and <code>zoogY</code> to each drawing function) is to use the Processing function <code>translate()</code>.  <code>translate()</code> specifies a horizontal and vertical offset for shapes in the display window.  In cases such as this, it can be more convenient to set an offset via <code>translate()</code> rather implement the math in each subsequent line of code. Here is an example implementation that moves Zoog relative to <code>mouseX</code> and <code>mouseY</code>.</p>

<div data-type="example" id="translated_zoog">
<h5>Translated Zoog</h5>

<figure class="float-right" id="fig_04_11_zoog_translated"><img alt="Image" src="images/fig_04_11_zoog_translated.png"/>
<figcaption> </figcaption>
</figure>

<pre data-type="programlisting">
void setup() {
  size(200, 200);
}

void draw() {
  background(255);
  rectMode(CENTER);
  ellipseMode(CENTER);
  
  translate(mouseX, mouseY);<span class="callout-bubble width-5">All shapes drawn after <code>translate()</code> will be set relative to <code>mouseX</code> and <code>mouseY</code>.</span>
  
  // Draw Zoog's body
  stroke(0);
  fill(175);
  rect(0, 0, 20, 100);

  // Draw Zoog's head
  stroke(0);
  fill(255);
  ellipse(0, -30, 60, 60);
  // Draw Zoog's eyes
  stroke(0);
  fill(0);
  ellipse(-19, -30, 16, 32);
  ellipse( 19, -30, 16, 32);

  // Draw Zoog's legs
  stroke(0);
  line(-10, 50, -20, 60);
  line( 10, 50, 20, 60);
}</pre>
</div>

<p>There is a lot more to translation than what I've very briefly shown you here. So much so that an entire chapter later in this book is dedicated to <code>translate()</code> and other related functions <a href="#translation_and_rotation_left_parenthesi" data-type="xref">#translation_and_rotation_left_parenthesi</a> known as <em>transformations</em>.  Translation, for example, is required to rotate shapes in Processing as well as a key to unlocking how to draw in virtual three-dimensional space.  However, I'm going to stop here since the first half of this book's focus is the fundamentals of programming.  I'll leave more advanced topics in computer graphics for later.  However, if you feel that exploring transformations now might add to your own work, it would not be so unreasonable to briefly skip to <a href="#translation_and_rotation_left_parenthesi" data-type="xref">#translation_and_rotation_left_parenthesi</a> and read up until <a href="#rotating_many_things_using_objects" data-type="xref">#rotating_many_things_using_objects</a> before returning to read <a href="#conditionals" data-type="xref">#conditionals</a>. There the discussion starts to include topics I have not yet covered up until now.</p>
</section>