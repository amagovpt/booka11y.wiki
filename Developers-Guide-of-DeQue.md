<table id="main-table" class="main-table data">
                  <thead>
                      <tr>
                          <th scope="col" class="sc"> <p><span>WCAG</span></p>
                          </th>
                          <th scope="col" class="structural"> <p><span>Element(s)</span></p>
                          </th>
                          <th scope="col" class="dequeSc"> <p><span>Deque Criteria</span></p>
                          </th>
                          <th scope="col" class="desc"> <p><span>Guideline Description</span></p>
                          </th>
                          <th scope="col" valign="top" class="impact"> <p><span>Impact</span></p>
                          </th>
                          <th scope="col" valign="top" class="auto"> <p>Testing</p>
                          </th>
                      </tr>
                  </thead>
                  <tbody>
                      <tr>
                          <td valign="top" class="sc"><p><span><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html">WCAG 1.1.1</a></span> (A)</p></td>
                          <td valign="top" class="structural"><a href="https://dequeuniversity.com/checklists/web/images">Images</a></td>
                          <td valign="top" class="dequeSc"><p> <a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.1.1/1.1.1.a">WCAG 1.1.1.a (Active Images)</a></p></td>
                          <td valign="top" class="desc"><p><span><strong>Description:</strong> </span></p>
                              <p><span>All linked images MUST have descriptive alternative text (alt attribute value, title attribute value, aria-label property or aria-labelledby property) that serves the same purpose and presents the same information as the linked image.</span></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Alt text is required on all images and AREA elements.</span></li>
                                  <li class="li6"><span>A linked dynamically changing image must have alt text that corresponds to the visually displayed image.</span></li>
                                  <li class="li6"><span>Alt text must always serve the same meaning — if text is embedded in an image, the alt text must include the exact text that is embedded in the image. See 1.4.5.a for Images of Text.</span></li>
                                  <li class="li6"><span>Alt text must not have typos and punctuation differences. (e.g. missing spaces)</span></li>
                              </ul>
                              <p><strong>Implementation:</strong> </p>
                              <p>Wrap the image in an anchor element and use alt attribute in the image element to convey the purpose of the active image. Avoid duplicating the link text.</p>
                              <ul>
                                  <li class="li6"><span>A server-side image map must have an equivalent set of text links and/or text alternative to alert the user that these links are available.</span></li>
                              </ul>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>Alt text for a linked image should not duplicate the adjacent link text for the same resource / destination.</span></li>
                                  <li class="li6"><span>Alt text for an image inside a link or button should not duplicate the text content of the link or button. The alt text should be null.</span></li>
                                  <li class="li6"><span>Alt text value should be less than 150 characters.</span></li>
                                  <li class="li6"><span>Alt text should include text to represent the trademark, service mark, registered trademark or copyright symbol that is embedded in the image.</span></li>
                                  <li class="li6"><span>Alt text should succinctly describe the image content without being too verbose.</span></li>
                              </ul></td>
                          <td valign="top" class="impact"><p><span>Critical</span></p></td>
                          <td valign="top" class="auto">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html">WCAG 1.1.1</a></span> (A)</p></td>
                          <td valign="top" class="td37"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/images">Images<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.1.1/1.1.1.b">WCAG 1.1.1.b (Informative Images)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Images that convey content MUST have descriptive alternative text (alt attribute value, title attribute value, aria-label property or aria-labelledby property) that serves the same purpose and presents the same information as the image.</span></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Alt text is required on all images and AREA elements.</span></li>
                                  <li class="li6"><span>A linked dynamically changing image must have alt text that corresponds to the visually displayed image.</span></li>
                                  <li class="li6"><span>Alt text must always serve the same meaning — if text is embedded in an image, the alt text must include the exact text that is embedded in the image. See 1.4.5.a for Images of Text.</span></li>
                                  <li class="li6"><span>Alt text must not have typos and punctuation differences. (e.g. missing spaces)</span></li>
                                  <li class="li6"><span>A server-side image map must have an equivalent set of text links and/or text alternative to alert the user that these links are available.</span></li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><span>Implement informative images in the foreground and use the image element with the alt attribute.</span></p>
                              <p><span>Avoid using images of text, unless a particular presentation of text is essential to the information being conveyed. (Not Common; but will be for Logos, Trademarks, Copyrights,and Service Marks. <i>See 1.4.5.a for Images of Text</i></span></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>Alt text for a linked image should not duplicate the adjacent link text for the same resource / destination.</span></li>
                                  <li class="li6"><span>Alt text for an image inside a link or button should not duplicate the text content of the link or button. The alt text should be null.</span></li>
                                  <li class="li6"><span>Alt text value should be less than 150 characters.</span></li>
                                  <li class="li6"><span>Alt text should include text to represent the trademark, service mark, registered trademark or copyright symbol that is embedded in the image.</span></li>
                                  <li class="li6"><span>Alt text should succinctly describe the image content without being too verbose.</span></li>
                              </ul></td>
                          <td valign="top" class="td46"><p><span>Serious</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html">WCAG 1.1.1</a></span> (A)</p></td>
                          <td valign="top" class="td26"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/images">Images<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.1.1/1.1.1.c">WCAG 1.1.1.c (Complex Images)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>Images that are too complex to be fully described in a short text alternative MUST have their purpose described using alt text. Equivalent text alternatives to complex images MUST be provided in context or on a separate page (linked and/or referenced via longdesc or aria-describedby property).</span></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>If short alt text is not sufficient, ensure a long description has been provided: </span>
                                      <ul>
                                          <li><span>In the context of the page OR </span></li>
                                          <li><span> In a link adjacent to the complex graphic OR </span></li>
                                          <li><span> Via the longdesc attribute.</span></li>
                                      </ul>
                                  </li>
                                  <li class="li6"><span>The long text alternative must be appropriate and adequately convey the images meaning.</span></li>
                                  <li class="li6"><span>The long text alternative must not have typos and punctuation differences. <br>
                                      See 1.4.5.a for Images of Text.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p>Create a separate page to describe complex images. If the same visual representation can be created without using an image — create with HTML, CSS, and real text.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>Alt text value should be less than 150 characters.</span></li>
                                  <li class="li6"><span>Alt text should include text to represent the trademark, service mark, registered trademark or copyright symbol that is embedded in the image.</span></li>
                                  <li class="li6"><span>Alt text should succinctly describe the image content without being too verbose.</span> </li>
                              </ul>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Serious</span></p></td>
                          <td valign="top" class="td28">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html">WCAG 1.1.1</a></span> (A)</p></td>
                          <td valign="top" class="td37"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/images">Images<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.1.1/1.1.1.d">WCAG 1.1.1.d (Decorative Images)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Images that do not convey content, are decorative, or with content that is already conveyed in text MUST be given null alternative text (alt=""), ARIA role="presentation" or implemented as CSS backgrounds.</span></p>
                              <p><strong>Meaning:</strong></p>
                              <p>Alt text is not appropriate. Decorative images must have an empty alt attribute (alt="") or role="presentation" and if applicable, have an empty title (title="") attribute. OR implement the decorative image in CSS.</p>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>Alt text for a linked image should not duplicate the adjacent link text for the same resource / destination because it creates a stutter effect.</span></li>
                                  <li class="li6"><span>Alt text for an image inside a link or button should not duplicate the text content of the link or button. The alt text should be null.</span> </li>
                              </ul>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Moderate</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html">WCAG 1.1.1</a></span> (A)</p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/images">Images<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.1.1/1.1.1.e">WCAG 1.1.1.e (CSS Images)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>CSS images are either pure decoration or MUST have an aria-label or aria-labelledby on the containing element such as a div, which provides the text alternative.</span></p>
                              <p><strong>Meaning:</strong></p>
                              <p>A CSS image must not convey information.</p>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>Alt text for a linked image should not duplicate the adjacent link text for the same resource / destination because it creates a stutter effect.</span></li>
                                  <li class="li6"><span>Alt text for an image inside a link or button should not duplicate the text content of the link or button. The alt text should be null.</span></li>
                                  <li class="li6"><span>Alt text should include text to represent the trademark, service mark, registered trademark or copyright symbol that is embedded in the image. In these cases, it is best to ensure these images are foreground images and not in CSS.</span> </li>
                              </ul>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html">WCAG 1.1.1</a></span> (A)</p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/images">Images<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.1.1/1.1.1.f">WCAG 1.1.1.f – (Input Type Images)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Input type image form fields MUST have a non-empty alt attribute (alt attribute value, title attribute value, aria-label property or aria-labelledby property). Form buttons MUST have a descriptive value. Form inputs MUST have associated text labels or, if labels cannot be used, MUST provide a descriptive title or aria-label attribute.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Input type image form fields must have a non-empty alt attribute (alt attribute value, title attribute value, aria-label property or aria-labelledby property). Form buttons must have a descriptive value. Form inputs must have associated text labels or, if labels cannot be used, must provide a descriptive title or aria-label attribute. <i>See 1.3.1.c (Programmatic Labels); 3.3.2.a (Visible Labels) and 2.4.6.b (Descriptive Labels)</i></span></li>
                                  <li class="li6"><span>Alt text is required on all images and AREA elements.</span></li>
                                  <li class="li6"><span>Alt text must always serve the SAME meaning — if text is embedded in an image, the alt text must include the exact text that is embedded in the image. See 1.4.5.a for Images of Text.</span></li>
                                  <li class="li6"><span>Alt text must not have typos and punctuation differences. (e.g. missing spaces)</span></li>
                                  <li class="li6"><span>A server-side image map must have an equivalent set of text links and/or text alternative to alert the user that these links are available.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p>Avoid placing text in button elements. Use CSS or background images, and HTML text to lay over the image that will become a button, or other form input element.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>Alt text value should be less than 150 characters.</span></li>
                                  <li class="li6"><span>Alt text should include text to represent the trademark, service mark, registered trademark or copyright symbol that is embedded in the image.</span></li>
                                  <li class="li6"><span>Alt text should succinctly describe the image content without being too verbose.</span> </li>
                              </ul>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Serious</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html">WCAG 1.1.1</a></span> (A)</p></td>
                          <td valign="top" class="td47"><ul>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/images">Images<span class="s3"></span></a></span></li>
                              <li><span class="p8"></span><span class="p9"><a href="https://dequeuniversity.com/checklists/web/captcha">CAPTCHA<span class="s5"></span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.1.1/1.1.1.g">WCAG 1.1.1.g (Captcha)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>CAPTCHA tests MUST have descriptive text alternatives describing the purpose of the CAPTCHA, and alternate forms using different modalities MUST be provided to address the needs of people with different disabilities.</span></p>
                              <p><strong>Meaning:</strong></p>
                              <p><span>Two human senses must be used to solve the CAPTCHA. For example, the CAPTCHA has a visual and audible puzzle option so the user is able to choose one or the other.</span></p>
                              <p><strong>Implementation:</strong></p>
                              <p><span>CAPTCHA's should be avoided when possible. BUT, if a CAPTCHA </span><span class="s2">must</span><span> be used, implement re-CAPTCHA: <a href="https://www.google.com/recaptcha/intro/">https://www.google.com/recaptcha/intro/</a></span></p>
                              <p></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><span>Avoid use of CAPTCHA elements. If bots are of concern, implement a hidden field after the form(s) submit button, then hide it with CSS display:none (so screen readers would not read it), and give it a descriptive explicit label that clearly indicates that the user should not place anything within the field. Pair this technique along with a basic naughty word list and a form submission time detection (if form is submitted n less than 3 seconds or more than 30 minutes).</span><span><br>
                              </span></p>
                              <p><span><i>Important Note:</i> A<i> CAPTCHA is not available that can not be solved by bots. - Computer software that mimics how the human visual cortex works can solve text-based CAPTCHA challenges</i></span></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html">WCAG 1.1.1</a></span> (A)</p></td>
                          <td valign="top" class="td48"><ul>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/images">Images<span class="s3"></span></a></span></li>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/audiovideo">Audio and Video<span class="s3"></span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.1.1/1.1.1.h">WCAG 1.1.1.h (Audio or Video)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Text alternatives MUST be provided to identify the purpose of the video or audio content.</span></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Alt text must be present to describe the media element to assistive technology.</span></li>
                                  <li class="li6"><span>Alt text must be appropriate and match the intent of the media.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><span><i>No Best Practice Recommendations</i></span></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Serious</span></p></td>
                          <td valign="top" class="td39">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-av-only-alt.html">WCAG 1.2.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/audiovideo">Audio and Video<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.2.1/1.2.1.a">WCAG 1.2.1.a (Prerecorded Audio Only)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>Prerecorded audio web-based files such as mp3 files and audio podcasts MUST come with an adjacent or easily reachable descriptive text transcript or verbatim.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>A text transcript of all dialogue must be provided and be clearly visible on the page and within the same container media element.</span></li>
                                  <li class="li6"><span>A text transcript must provide textual representations of important sound effects or visual cues and identify all speakers.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><span><i>No Best Practice Recommendations</i></span></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-av-only-alt.html">WCAG 1.2.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/audiovideo">Audio and Video<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.2.1/1.2.1.b">WCAG 1.2.1.b (Prerecorded Video Only – No Dialogue)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Prerecorded video files that contain no dialog MUST come with an adjacent or easily reachable text or audio description of what happens on the visual track.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p><span>A text OR audio description must be provided:</span></p>
                              <ul>
                                  <li><span>that adequately describes the video content;</span></li>
                                  <li><span> is easy for all users to locate and</span></li>
                                  <li><span> that describes important video only content.</span></li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p>Provide a link to textual information that provides comparable information (e.g., for a traffic Webcam, a municipality could provide a link to the text traffic report.).</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><em><span>No Best Practice Recommendations</span></em></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Critical</span></p></td>
                          <td valign="top" class="td39">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-captions.html">WCAG 1.2.2<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/audiovideo">Audio and Video<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.2.2/1.2.2.a">WCAG 1.2.2.a (Prerecorded)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>Prerecorded, web-based video files MUST come with text-based synchronized captions.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Open (always visible) OR closed captions must be provided.</span></li>
                                  <li class="li6"><span>Captions must include all dialogue, important sound effects and identify speakers.</span></li>
                                  <li class="li6"><span>If a multimedia alternative is available with captions the alternative must be synchronized with the captions and be labeled as an alternative.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <ul>
                                  <li class="li6"><span>Use open (always visible) captions on by default.</span></li>
                                  <li class="li6"><span>If the clip has no sound, provide a note saying “No sound is used in this clip”.</span></li>
                                  <li class="li6"><span>If there are audio tracks for different languages, provide captions using Synchronized Multimedia Integration Language or SMIL.</span>
                                      <p></p>
                                  </li>
                              </ul>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><span>A full text transcript should be available that includes information that would be in both the caption and video description, so that it is a complete representation of the material.</span></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-audio-desc.html">WCAG 1.2.3<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/audiovideo">Audio and Video<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.2.3/1.2.3.a">WCAG 1.2.3.a (Prerecorded Video – with Dialogue)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Prerecorded video files containing essential information that is only conveyed visually MUST come with an adjacent or easily reachable full text alternative describing the important visual details OR an audio description track.</span><span><br>
                                </span></p>
                              <p><span>Note: If conforming to Level AA, this checkpoint is a duplicate and considered "N/A". See 1.2.5.a Audio Descriptions (prerecorded) for requirement.</span></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Prerecorded video files containing essential information that are only conveyed visually must come with an adjacent or easily reachable full text alternative describing the important visual details OR an audio description track.</span></li>
                                  <li class="li6"><span>The audio description must be correct and appropriate for the video. <br>
                                      <i>See 1.2.5.a - (Audio Descriptions (Prerecorded))</i></span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><span>Use SMIL to provide audio description in multiple languages</span></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><span><i>No Best Practice Recommendations</i></span></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Critical</span></p></td>
                          <td valign="top" class="td39">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-real-time-captions.html">WCAG 1.2.4<span class="s3"></span></a></span><span> (AA)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/audiovideo">Audio and Video<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span>WCAG 1.2.4.a (Captions <a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/aa/1.2.4/1.2.4.a">(Live))</a></span></p></td>
                          <td valign="top" class="td31"><p><span>All live multimedia files that contain audio MUST come with text-based synchronized captions.</span></p>
                              <p><strong>Meaning:</strong></p>
                              <p><i>Not Applicable to general at this time, as no live broadcasts are made to the public.</i></p>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><span><i>No Best Practice Recommendations</i></span></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/media-equiv-audio-desc-only.html">WCAG 1.2.5<span class="s3"></span></a></span><span> (AA)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/audiovideo">Audio and Video<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/aa/1.2.5/1.2.5.a">WCAG 1.2.5.a - (Audio Descriptions (Prerecorded))</a></span></p></td>
                          <td valign="top" class="td42"><p><span>All web-based video files containing essential information that is only conveyed visually MUST come with a synchronized soundtrack with audio description in which gaps in dialogue are used to convey essential information regarding the visual content.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p><span>Video files containing essential information that is only conveyed visually must come with a synchronized soundtrack with audio description which conveys essential information regarding the visual content during gaps in dialogue.</span></p>
                              <p><span><i>See 1.2.2.a (Prerecorded)</i></span></p>
                              <p><strong>Implementation:</strong></p>
                              <ul>
                                  <li class="li6"><span>If the clip has no sound, provide a note saying “No sound is used in this clip”.</span></li>
                                  <li class="li6"><span>If there are audio tracks for different languages, provide captions using SMIL.</span> </li>
                              </ul>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><span><i>No Best Practice Recommendations</i></span></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Critical</span></p></td>
                          <td valign="top" class="td39">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-programmatic.html">WCAG 1.3.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><ul>
                              
                              <li><span class="p8"></span><span class="p9"><a href="https://dequeuniversity.com/checklists/web/links">Links<span class="s5"></span></a></span></li>
                              <li><span class="p10"></span><span class="p9"><a href="https://dequeuniversity.com/checklists/web/markup-validity">Markup Validity<span class="s5"></span></a></span></li>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/other-semantics">Other Semantics<span class="s3"></span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.3.1/1.3.1.a">WCAG 1.3.1.a (Semantics)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>Elements MUST be used according to their meaning, not because of the way they appear visually.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p><span>If the technology used provides semantic structure to convey the relationships between information:</span></p>
                              <ul>
                                  <li class="li6"><span>Use semantic markup to mark emphasized or special text.</span></li>
                                  <li class="li6"><span>Use text to convey information that is conveyed by variations of presentation of text.</span></li>
                                  <li class="li6"><span>Separate information and structure from presentation.</span></li>
                                  <li><span>Convey relationships between information by using web page structure: <br>
                                      </span>
                                      <ul>
                                          <li><span>Semantic markup when color cues are used <br>
                                              </span></li>
                                          <li><span>ol, ul and dl for lists <br>
                                              </span></li>
                                          <li><span> h1-h6 to identify headings <br>
                                              </span></li>
                                          <li><span> Functions of the Document Object Model to add content to a page.</span></li>
                                      </ul>
                                  </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <ul>
                                  <li class="li6"><span>Use native HTML whenever possible and according to the W3C specifications.</span></li>
                                  <li class="li6"><span>Implement a correct hierarchical heading structure.</span></li>
                                  <li class="li6"><span>Use STRONG to indicate importance. Use EM to indicate emphasis. Use STRONG or EM as a last resort.</span> </li>
                              </ul>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p>Use HTML according to the W3C specifications.</p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Moderate</span></p></td>
                          <td valign="top" class="td28">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-programmatic.html">WCAG 1.3.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/tables">Tables</a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.3.1/1.3.1.b/">WCAG 1.3.1.b (Data Tables)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Data cells MUST be explicitly associated with header cells for data tables, and descriptive table captions and summaries MAY be provided where appropriate.</span></p>
                              <p><span>(Simple Data Tables: &lt;TH&gt; Complex Data Tables: &lt;TH&gt; Header/ID [SCOPE - optional])</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p><span>General requirements for all data tables:</span></p>
                              <ul>
                                  <li class="li6"><span>Tabular data must be marked up in a table.</span></li>
                                  <li class="li6"><span>Tables must have header cell markup.</span></li>
                                  <li class="li6"><span>Tables must not contain blank &lt;th&gt; cells. Use &lt;td&gt; element instead.</span></li>
                                  <li class="li6"><span>The relationship between data cells and the corresponding header cells must be properly associated.</span></li>
                                  <li class="li6"><span>If caption elements are present, caption elements must associate with the data table.</span><span><br>
                                  </span></li>
                              </ul>
                              <p><span>Specific to Simple Tables:</span></p>
                              <ul>
                                  <li class="li6"><span>The scope attribute must have a valid value and properly convey the header-cell relationships. Valid values are row, col, rowgroup, or colgroup.</span></li>
                                  <li class="li6"><span>The scope attribute must not be used on &lt;td&gt; elements. Use &lt;th&gt; element instead.</span><span><br>
                                      </span></li>
                              </ul>
                              <p><span><br>
                                  </span></p>
                              <p><span>Specific to Layout Tables:</span></p>
                              <ul>
                                  <li class="li6"><span>Header cell (&lt;th&gt;) markup must not be used within a layout table.</span></li>
                                  <li class="li6"><span>A non-empty &lt;caption&gt; element or summary attribute must not be used on a layout table.</span><span><br>
                                  </span></li>
                              </ul>
                              <p><span>Specific to Complex Tables:</span></p>
                              <ul>
                                  <li class="li6"><span>Complex tables must use the headers + id method to mark up column and row header cells.</span></li>
                                  <li class="li6"><span>The headers + id association must be correct. Headers must not reference a non-existent id or the wrong id.</span></li>
                                  <li class="li6"><span>All &lt;td&gt; elements must contain a headers attribute. Each headers attribute must list the id values of all associated &lt;th&gt; elements.</span></li>
                                  <li class="li6"><span>All &lt;th&gt; elements must contain an id attribute. The id allows the header cells to be referenced by data cells.</span></li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <ul>
                                  <li class="li6"><span>Avoid complex tables when possible - When a data table is complex, try breaking the complex table into separate simple tables.</span></li>
                                  <li class="li6"><span>Avoid Layout Tables! — Use CSS and Semantic Markup to create layout</span></li>
                                  <li class="li6"><span>Avoid complex tables when possible - When a data table is complex, try breaking the complex table into separate simple tables.</span>
                                      <p></p>
                                  </li>
                              </ul>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>Tables should use the caption element to programmatically associate a visual name with the data table.</span></li>
                                  <li class="li6"><span>Super complex tables should be separated into simple tables.</span></li>
                                  <li class="li6"><span>Layout and data tables should not be nested.</span></li>
                                  <li class="li6"><span>SUMMARY attribute and CAPTION element should not be identical.</span></li>
                                  <li class="li6"><span>Tables should only be used for tabular data. Avoid layout tables.</span></li>
                                  <li class="li6"><span>Name value pairs should be marked up as a data table.</span></li>
                                  <li class="li6"><span>A table that has both row and column headers should use the SCOPE attribute in each header.</span></li>
                              </ul></td>
                          <td valign="top" class="td46"><p><span>Critical</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-programmatic.html">WCAG 1.3.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/form-validation-feedback">Form Validation and Feedback<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.3.1/1.3.1.c">WCAG 1.3.1.c (Programmatic Labels)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>Labels MUST be programmatically associated with form input elements, using label (explicit or implicit), title, aria-labelledby or aria-label.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Form elements must have visible labels that are explicitly or implicitly associated with the form input. Label input fields using a method that defines their accessible text, such as an implicit/explicit label, aria-label, or aria-labelledby attribute. <i>See 3.3.2.a (Visible Labels)</i></span></li>
                                  <li class="li6"><span>Button elements are self labeling, so button elements do not require a separate label. </span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <ul>
                                  <li class="li6"><span>Label input fields using the LABEL element.</span></li>
                                  <li class="li6"><span>Associate the label with the corresponding form element using the explicit for/id method.</span> </li>
                              </ul>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>Avoid the TITLE attribute as it duplicates the LABEL.</span></li>
                                  <li class="li6"><span>Avoid orphaned form labels. Each form LABEL should be associated with its corresponding form element.</span> </li>
                              </ul>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-programmatic.html">WCAG 1.3.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/form-validation-feedback">Form Validation and Feedback<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.3.1/1.3.1.d">WCAG 1.3.1.d (Group Related Form Elements)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>For groups of related controls where the individual labels for each control do not provide a sufficient description, fieldset and legend (or ARIA) MUST be used to describe the relationship.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p>A group label (fieldset and legend or role="group") must be associated with groups of controls such as checkboxes, radio inputs or other related inputs to help completely convey the purpose of individual checkboxes in the grouping. <i>See 3.3.2.a (Visible Labels)</i></p>
                              <p><strong>Implementation:</strong></p>
                              <p>Use native HTML whenever possible and according to the W3C specifications.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p>FIELDSET should always have a LEGEND element.</p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Critical</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-programmatic.html">WCAG 1.3.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/headings">Headings</a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.3.1/1.3.1.e">WCAG 1.3.1.e (Headings)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>Headings MUST be marked up using real HTML heading elements</span></p>
                              <p><span>(&lt;H1&gt;-&lt;H6&gt; or &lt;div role="Heading" Aria-level="1"&gt;).</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Text that does not define a section of the page, or an area of content must not use H1-H6 elements.</span></li>
                                  <li class="li6"><span>If text indicates structure, level or architecture to the page — that element must use H1-H6 elements. Text size is irrelevant for headings. (Size and style can be implemented via CSS).</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <ul>
                                  <li class="li6"><span>Use native HTML whenever possible and according to the W3C specifications.</span></li>
                                  <li class="li6"><span>Implement a correct hierarchical heading structure.</span> </li>
                              </ul>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>All heading elements should have content.</span></li>
                                  <li class="li6"><span>Heading levels should not be skipped.</span></li>
                                  <li class="li6"><span>There should be at least one H1 per page.</span></li>
                                  <li class="li6"><span>There should only be one H1 per page.</span></li>
                              </ul></td>
                          <td valign="top" class="td35"><p><span>Serious</span></p></td>
                          <td valign="top" class="td28">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-programmatic.html">WCAG 1.3.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/lists">Lists</a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.3.1/1.3.1.f">WCAG 1.3.1.f (Lists)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Lists MUST be marked up using real HTML list elements</span></p>
                              <p><span>(&lt;ul&gt;, &lt;ol&gt;, &lt;dl&gt; or &lt;div role="list"&gt; &amp; role="listitem").</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Lists must be marked up using real HTML list elements (ul, ol, dl, or div role='list' and role='listitem').</span></li>
                                  <li class="li6"><span>List elements must be used according to the semantic meaning.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p>Use native HTML whenever possible and according to the W3C specifications.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><span><i>No Best Practice Recommendations</i></span></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Serious</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-sequence.html">WCAG 1.3.2<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><ul>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/reading-focus-order">Reading, Focus Order<span class="s3"></span></a></span></li>
                              <li><span class="p8"></span><span class="p9"><a href="https://dequeuniversity.com/checklists/web/within-page-navigation">Within-Page Navigation<span class="s5"></span></a></span></li>
                              <li><span class="p10"></span><span class="p9"><a href="https://dequeuniversity.com/checklists/web/dynamic">Dynamic Content (JavaScript, AJAX)<span class="s5"></span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.3.2/1.3.2.a">WCAG 1.3.2.a (Reading Order)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>The reading and navigation order (determined by code order) MUST be logical and intuitive.</span></p>
                              <p><span><br>
                                  </span></p>
                              <p><span>While it is BEST PRACTICE to make reading order and visual order match (identical), It is NOT a true failure UNLESS meaning is really changed by the order.</span></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>The order of the content on a web page must be ordered in such a way that provides a meaningful sequence.</span></li>
                                  <li class="li6"><span>Mark meaningful sequences in content using one of the following techniques AND order the content in a meaningful sequence for those sequences:</span></li>
                                  <li class="li11"><span> Use Unicode right-to-left mark (RLM) or left-to-right mark (LRM) to mix text direction inline</span></li>
                                  <li class="li6"><span> Make DOM order match visual order (exceptions may be applicable on a case by case basis.)</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <ul>
                                  <li class="li6"><span>Use left-justified text for languages that are written left to right and right-justified text for languages that are written right-to-left</span></li>
                                  <li class="li6"><span>Provide a link to linearized rendering</span></li>
                                  <li class="li6"><span>Provide a style switcher between style sheets that affect presentation order.</span>
                                      <p></p>
                                  </li>
                              </ul>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p>Linked in page references, such as footnotes, should add a return-to-trigger link back to the footnote.</p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-sequence.html">WCAG 1.3.2<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td48"><p><span><br>
                                </span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.3.2">WCAG 1.3.2</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Dynamically generated content following user interaction MUST meet one of the following: assistive technology is automatically made aware of the new content OR the new content is the very next thing the assistive technology will encounter on the page.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Content must not be inserted into the page at an incorrect location.</span></li>
                                  <li class="li6"><span>When modals open, the content of the modal must be immediately announced by assistive technology.</span></li>
                                  <li class="li6"><span>If dynamically added content is inserted or appears on a page without the user's action or knowledge - that new content must be announced immediately.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Serious</span></p></td>
                          <td valign="top" class="td39">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-understanding.html">WCAG 1.3.3<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/visual-cues">Visual Cues<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.3.3/1.3.3.a">WCAG 1.3.3.a (Visual Cues)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>Instructions provided to users MUST rely on more than just visual cues.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Information/instruction must not rely on visual cues to locate a location or shape without the use of an equal text description to convey the information.</span></li>
                                  <li class="li6"><span>Information/instruction must not be presented in a manner that requires the user to see - without a secondary method to convey the same information.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p>Use an image with a text alternative for graphical symbols instead of a Unicode font glyph with the desired graphical appearance but different meaning.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-understanding.html">WCAG 1.3.3<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/visual-cues">Visual Cues<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.3.3/1.3.3.b">WCAG 1.3.3.b (Sound Cues)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Instructions provided to users MUST rely on more than just sound or auditory cues.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p>Information/instruction must not be presented in a manner that requires the user to hear sound - without a secondary method to convey the same information.</p>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Critical</span></p></td>
                          <td valign="top" class="td39">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-without-color.html">WCAG 1.4.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><ul>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/color-contrast">Color and Contrast<span class="s3"></span></a></span></li>
                              <li><span class="p8"></span><span class="p9"><a href="https://dequeuniversity.com/checklists/web/links">Links<span class="s5"></span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.4.1/1.4.1.a">WCAG 1.4.1.a (Color as Information)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>Color MUST NOT be used as the sole method of conveying content or distinguishing visual elements.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Color alone must not be used as the SOLE method to identify error(s) on form field(s).</span></li>
                                  <li class="li6"><span>Color alone must not be used to convey meaning or information that can not be determined in another way.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Ensure that all CTA elements (like buttons) are not placed on backgrounds that do not meet or exceed the 4.5:1 contrast ratio</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-without-color.html">WCAG 1.4.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/color-contrast">Color and Contrast<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.4.1/1.4.1.b">WCAG 1.4.1.b (Link Color Contrast)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Color alone MUST NOT be used to distinguish links from surrounding text unless the color contrast between the link and the surrounding text is at least 3:1 and an additional differentiation is provided when the link is hovered or receives focus.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>On hover AND focus (hover with a mouse, focus with a keyboard) a link has an additional visual clue that identifies the element as a link. An example is changing the text to appear with an underline .</span></li>
                                  <li class="li6"><span>The link color contrast AND its surrounding text (and background color) must be at least 3:1 or greater when not interacted with. <br>
                                      <i>See 1.4.3.a (Color Contrast (regular text)) and 1.4.3.b (Color Contrast (large text))</i></span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p>Always use an additional indicator other then color on links and use colors that meet or exceed 4.5:1 contrast ratios</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><span>Linked text that is surrounded by non-link text (falling within a paragraph) should use more than color alone to indicate action to user. This can be done by:</span></p>
                              <ul>
                                  <li><span>Ensure the link has an underline always displayed, when it is surrounded by plain text. (with our without focus)</span></li>
                                  <li><span>Change the color of the link to a third color when the link has been previously selected as defined by the browsers history.</span></li>
                              </ul>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Serious</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-dis-audio.html">WCAG 1.4.2<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/audiovideo">Audio and Video<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/1.4.2/1.4.2.a">WCAG 1.4.2.a (Audio Control)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>A mechanism MUST be provided to stop, pause, mute, or adjust volume for audio that automatically plays on a page for more than 3 seconds.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Media or sound must not auto-play without the user triggering the action.</span></li>
                                  <li class="li6"><span>A control must be available for users to stop, pause, or adjust the volume of the audio.</span></li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong> </p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html">WCAG 1.4.3<span class="s3"></span></a></span><span> (AA)</span></p></td>
                          <td valign="top" class="td48"><ul>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/color-contrast">Color and Contrast<span class="s3"></span></a></span></li>
                              <li><span class="p8"></span><span class="p9"><a href="https://dequeuniversity.com/checklists/web/links">Links<span class="s5"></span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/aa/1.4.3/1.4.3.a">WCAG 1.4.3.a (Color Contrast (regular text))</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Regular text and images of regular text MUST have a contrast ratio of at least 4.5 to 1 with the background.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p><span>Regular text (text sized below 18 point or text sized below 14 point bold) and images of regular text must have a contrast ratio of at least 4.5 to 1 with the background.</span></p>
                              <p><span><br>
                                  </span></p>
                              <p><span><i>Exceptions: Color Contrast is not required on Disabled/Inactive form controls and on Logotype.</i></span></p>
                              <p><strong>Implementation:</strong></p>
                              <ul>
                                  <li class="li6"><span>When using gradients or background images with varied colors use one CSS Pixel of sufficient color contrast separating the font from the background colors.</span></li>
                                  <li class="li6"><span>Or using a color contrast picking tool pick the worst contrast pixel in the gradient (that is still within the height of the actual letter) + at least 1 pixel below the lowest letter and at least 1 pixel above the highest letter). If the worst pixel fails then the color contrast is not sufficient.</span></li>
                                  <li class="li6"><span>Hover/focus states must have sufficient color contrast.</span> </li>
                              </ul>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>The visual focus indicator should have at least a 4.5 to 1 color contrast ratio. While the minimum requirement for WCAG is any visual focus must be present including the simple default browser 1 px dotted outline, this may be very difficult to see.</span></li>
                                  <li class="li6"><span>The color contrast of visual information in icons should have a 4.5 to 1 color contrast ratio.</span>                              </li>
                              </ul>
                          <p></p></td>
                          <td valign="top" class="td46"><p><span>Serious</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html">WCAG 1.4.3<span class="s3"></span></a></span><span> (AA)</span></p></td>
                          <td valign="top" class="td47"><ul>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/color-contrast">Color and Contrast</a></span></li>
                              <li><span class="p8"><a href="https://dequeuniversity.com/checklists/web/color-contrast"></a></span><span class="s2"><a href="https://dequeuniversity.com/checklists/web/links">Links </a><a href="https://dequeuniversity.com/checklists/web/color-contrast"><span class="s3"></span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/aa/1.4.3/1.4.3.b">WCAG 1.4.3.b (Color Contrast (large text))</a></span></p></td>
                          <td valign="top" class="td31"><p><span>Large text and images of large text (at or over 18 point or 14 point bold) MUST have a contrast ratio of at least 3 to 1 with the background.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p><span>• Large text and images of large text (at or over 18 point or 14 point bold) MUST have a contrast ratio of at least 3 to 1 with the background.</span><span><br>
                              </span></p>
                              <p><span><i>Exceptions: Color Contrast is not required on Disabled/Inactive form controls and on Logotype.</i></span></p>
                              <p><strong>Implementation:</strong></p>
                              <ul>
                                  <li class="li6"><span>When using gradients or background images with varied colors use one CSS Pixel of sufficient color contrast separating the font from the background colors.</span></li>
                                  <li class="li6"><span>Or using a color contrast picking tool pick the worst contrast pixel in the gradient (that is still within the height of the actual letter) + at least 1 pixel below the lowest letter and at least 1 pixel above the highest letter). If the worst pixel fails then the color contrast is not sufficient.</span></li>
                                  <li class="li6"><span>Hover/focus states must have sufficient color contrast.</span> </li>
                              </ul>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>The visual focus indicator should have at least a 4.5 to 1 color contrast ratio. While the minimum requirement for WCAG is any visual focus must be present including the simple default browser 1 px dotted outline, this may be very difficult to see.</span></li>
                                  <li class="li6"><span>The color contrast of visual information in icons should have a 4.5 to 1 color contrast ratio.</span></li>
                              </ul>
                              <p>&nbsp;</p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Serious</span></p></td>
                          <td valign="top" class="td28">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-scale.html">WCAG 1.4.4<span class="s3"></span></a></span><span> (AA)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/text">Text<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/aa/1.4.4/1.4.4.a">WCAG 1.4.4.a (Resize (200%))</a></span></p></td>
                          <td valign="top" class="td42"><p><span>The page MUST be readable and functional when browser zoom is set to 200% of its initial size.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p>The page must be readable and functional when browser zoom is set to 200% of its initial size.</p>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>Pages are developed in a responsive design - upon change of screen size, or browser port size — the responsive layout appears.</span></li>
                                  <li class="li6"><span>If a page is not developed in a responsive way — avoid horizontal scrolling when the page content is resized to 200%. The content should be visible without scrolling horizontally.</span></li>
                              </ul></td>
                          <td valign="top" class="td46"><p><span>Serious</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-text-presentation.html">WCAG 1.4.5<span class="s3"></span></a></span><span> (AA)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/images">Images<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/aa/1.4.5/1.4.5.a">WCAG 1.4.5.a (Images of Text)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>If the same visual presentation can be made using text alone, an image MUST NOT be used to present that text.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p>Images must not contain text, unless it is required because of a Trade Name, Service Mark, Copyright, or Registered Trademark or there is a technological limitation (such as location/time based content).</p>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Serious</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/keyboard-operation-keyboard-operable.html">WCAG 2.1.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td37"><ul>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/device-independent-input">Device-Independent Input<span class="s3"></span></a></span></li>
                              <li><span class="p8"></span><span class="p9"><a href="https://dequeuniversity.com/checklists/web/links">Links<span class="s5"></span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/2.1.1/2.1.1.a">WCAG 2.1.1.a (Keyboard Navigation)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Page functionalities MUST be available using the keyboard, unless the functionality cannot be accomplished in any known way using a keyboard.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Page functionalities must be available using the keyboard alone unless the functionality cannot be accomplished in any known way using a keyboard.</span></li>
                                  <li class="li6"><span>Server-side image map must have text links for each active region.</span></li>
                                  <li class="li6"><span>Elements must not use device-dependent event handlers.</span></li>
                                  <li class="li6"><span>Instructions must be provided to explain non-standard keyboard interactions that are required to access an element.</span></li>
                                  <li class="li6"><span>Modal must have a method to dismiss/close it AND dismiss/close without submitting data.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p>Do not use technologies where a keyboard user can't interact with said element</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><span>Modals or layers that appear should close on ESC.</span></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Critical</span></p></td>
                          <td valign="top" class="td39">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p class="p12"><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/keyboard-operation-keyboard-operable.html">WCAG 2.1.1<span class="s6"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td49"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/device-independent-input">Device-Independent Input<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/2.1.1/2.1.1.b">WCAG 2.1.1.b (Shortcut Keys)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>Page-specified shortcut keys and accesskeys MUST NOT conflict with existing browser and screen reader shortcuts.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p><span>Accesskey attribute value must be unique and not be repeated elsewhere on the same page.<i> See 4.1.1.c Duplicate Attributes</i></span></p>
                              <p><span>Element must not conflict with existing browser or screen reader shortcut(s).</span></p>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p>Avoid accesskey attributes.</p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/keyboard-operation-trapping.html">WCAG 2.1.2<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td53"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/device-independent-input">Device-Independent Input<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/2.1.2/2.1.2.a">WCAG 2.1.2.a (Keyboard Trap)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Keyboard focus MUST NOT be locked or trapped in a particular page element and the user MUST be able to navigate to and from all navigable page elements using only a keyboard.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p>Using only a keyboard, the user must be able to move freely in and out of objects or content without having to use another tool or device to interact with the element; and is otherwise not stopped using only the keyboard.</p>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Critical</span></p></td>
                          <td valign="top" class="td39">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/time-limits-required-behaviors.html">WCAG 2.2.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/animation-motion-timed">Animation, Motion, and Timed Content<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/2.2.1/2.2.1.a">WCAG 2.2.1.a (Timing Adjustable)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>If a page or application has a time limit, the user MUST be given options to turn off, adjust, or extend that time limit.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>The user must be able to extend the session with the use of a keyboard.</span></li>
                                  <li class="li6"><span>The user must be allowed 20 seconds or more to extend the session with a single simple action (Ex: spacebar keypress) and must be given the ability to extend the time limit no less than 10 times.</span></li>
                                  <li class="li6"><span>Users must be warned before the time-out is reached through a textual notification - generally a modal window.</span></li>
                                  <li class="li6"><span>The mechanism (ie. Modal) must be visually accessible with a mouse, function and gain immediate focus with a keyboard and screen reader, and allow for the extended time to be selected.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p>Give a user a minimum of 90 seconds to make a selection to a timeout warning message.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/time-limits-pause.html">WCAG 2.2.2<span class="s3"></span></a></span> <span>(A)</span></p></td>
                          <td valign="top" class="td48"><ul>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/animation-motion-timed">Animation, Motion, and Timed Content<span class="s3"></span></a></span></li>
                              <li><span class="p9"><a href="https://dequeuniversity.com/checklists/web/images"><span class="s5">Images</span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/2.2.2/2.2.2.a">WCAG 2.2.2.a (Pause, Stop, or Hide Content)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Automatically moving, blinking, or scrolling content that lasts longer than 5 seconds MUST be able to be paused, stopped, or hidden by the user.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>The element must not contain moving or blinking content that lasts more than 5 seconds and does not have a mechanism to pause, stop or hide it.</span></li>
                                  <li class="li6"><span>Content not have text decoration:blink or use the BLINK element.</span></li>
                                  <li class="li6"><span>Marquee elements must not be used.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p>Avoid anything that moves, blinks, or changes without the user's control. (ie Auto changed carousels)</p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Critical</span></p></td>
                          <td valign="top" class="td39">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/time-limits-pause.html">WCAG 2.2.2<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/animation-motion-timed">Animation, Motion, and Timed Content<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/2.2.2/2.2.2.b">WCAG 2.2.2.b (Automatically Updating Content)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>Automatically updating content MUST be able to be paused, stopped, or hidden by the user or the user can manually control the timing of the updates.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Carousel must have a mechanism to pause, stop, or control the changing content.</span></li>
                                  <li class="li6"><span>Element must not contain automatically updating content that does not have a mechanism to pause, stop, hide, or control the timing of the updates.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><span>Structure: Use semantic structure for the carousel to support proper function of assistive technology.</span></p>
                              <p><span>Functionality: Add functionality to display and announce carousel items.</span></p>
                              <p><span>Animations: Add a transition animation between items and ensure users can stop and resume it.</span></p>
                              <p><span>Styling: Style the carousel to make sure it’s usable and readable by everyone.</span></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p>Avoid anything that moves, blinks, or changes without the user's control. (ie Auto changed carousels)</p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/seizure-does-not-violate.html">WCAG 2.3.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/animation-motion-timed">Animation, Motion, and Timed Content<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/2.3.1/2.3.1.a">WCAG 2.3.1.a (Flashing Content)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>A page MUST NOT contain content that flashes more than 3 times per second unless that flashing content is sufficiently small, the flashes are of low contrast and do not violate general flash thresholds.</span></p>
                              <p><strong>Meaning:</strong></p>
                              <p>Flashing content must not be used.</p>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Critical</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-skip.html">WCAG 2.4.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><ul>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/headings">Headings</a></span><br>
                              </li>
                              <li><span class="p9"><a href="https://dequeuniversity.com/checklists/web/links">Links</a></span><br>
                              </li>
                              <li><span class="p9"><a href="https://dequeuniversity.com/checklists/web/within-page-navigation">Within-Page Navigation<span class="s5"></span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/2.4.1/2.4.1.a">WCAG 2.4.1.a (Skip Navigation, Headings or Landmarks)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>A method MUST be provided to skip navigation and other page elements that are repeated across web pages. If a page has a proper heading structure and/or ARIA landmarks, this is a sufficient technique instead of a 'Skip to main content' link.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>The page must have a skip link, proper heading structure OR ARIA landmarks.</span></li>
                                  <li class="li6"><span>The skip link provided must function as expected and not be broken.</span></li>
                                  <li class="li6"><span>The skip link provided must become visible when it receives focus.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>ARIA landmarks should be used.</span></li>
                                  <li class="li6"><span>Page sections should be defined within ARIA landmarks.</span></li>
                                  <li class="li6"><span>A skip link should not be included when there is no repetitive block of content/links on the page. The presence of a skip link (when it is not needed) is confusing.</span></li>
                                  <li class="li6"><span>A skip nav link should be available to screen reader users and keyboard only users. While WCAG Success Criteria 2.4.1 can be passed with ARIA Landmarks and/or good heading structure, these methods are not as accessible to keyboard only users.</span></li>
                                  <li class="li6"><span>The skip link to the main content should be the first link on the page.</span></li>
                                  <li class="li6"><span>The skip nav link should work in webkit browsers. There is a bug in some versions of webkit. This is a browser bug, not a WCAG failure.</span> </li>
                              </ul>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Serious</span></p></td>
                          <td valign="top" class="td28">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-skip.html">WCAG 2.4.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/iframes">iframes<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/2.4.1/2.4.1.b">WCAG 2.4.1.b (Titles on Frames)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Frames MUST have descriptive, informative and unique titles.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Frames and iframes must have a unique &lt;title&gt;</span></li>
                                  <li class="li6"><span>Frame titles must not be duplicated on the same page.</span></li>
                                  <li class="li6"><span>The title must be meaningful to users, similar to a pages' &lt;title&gt; attribute.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Serious</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-title.html">WCAG 2.4.2<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/page-title">Page Titles<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/2.4.2/2.4.2.a">WCAG 2.4.2.a (Titles on Pages)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>Pages MUST have descriptive and informative page titles.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p>Pages must have a &lt;title&gt; attribute that is meaningful and descriptive to the page's content.</p>
                              <p><strong>Implementation:</strong></p>
                              <p><span>The title of each Web page should:</span></p>
                              <ul>
                                  <li class="li6"><span>Identify the subject of the Web page</span></li>
                                  <li class="li6"><span>Make sense when read out of context, for example by a screen reader or in a site map or list of search results</span></li>
                              </ul>
                              <p><span>Be short</span><span><br>
                                  </span></p>
                              <p><span>It may also be helpful for the title to:</span></p>
                              <ul>
                                  <li class="li6"><span>Identify the site or other resource to which the Web page belongs</span></li>
                                  <li class="li6"><span>Be unique within the site or other resource to which the Web page belongs</span>
                                      <p></p>
                                  </li>
                              </ul>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p>&nbsp;</p></td>
                          <td valign="top" class="td35"><p><span>Serious</span></p></td>
                          <td valign="top" class="td28">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-focus-order.html">WCAG 2.4.3<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td48"><ul>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/within-page-navigation">Within-Page Navigation</a></span><br>
                              </li>
                              <li><span class="p9"><a href="https://dequeuniversity.com/checklists/web/links">Links<span class="s5"></span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/2.4.3/2.4.3.a">WCAG 2.4.3.a (Focus Order)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>The navigation order of links, form elements, etc. MUST be logical and intuitive.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>When a field specific form error message is returned, focus must be moved to that error message or the field specific to the error.</span></li>
                                  <li class="li6"><span>Focus must be maintained (trapped) within a modal or overlay. Using only a keyboard, the user must not be able to interact with anything outside of the modal area.</span></li>
                                  <li class="li6"><span>When the modal is activated, focus must be automatically placed inside of the modal.</span></li>
                                  <li class="li6"><span>When the modal is closed, keyboard, screen reader and visual focus must be placed on the triggering element; or the element that last had focus before the modal appeared.</span></li>
                                  <li class="li6"><span>Content that is not in focus, must not be able to be interacted with by any user - unless it is brought into focus for all users.</span></li>
                                  <li class="li6"><span>A modal must not be the next thing in the sequential navigation order after the control that triggered the modal. For instance, a modal div container must not be inline of the code source directly following the triggering element; (ie. Link, button, timeout, etc.) but instead have that code must be placed at the bottom of the page code source.</span></li>
                                  <li class="li6"><span>Tab Order must be logical and intuitive, and follow the visual order and natural reading order of the page.</span></li>
                                  <li class="li6"><span>Tab Indexes with a POSITIVE integer (0(zero) or greater) must not be used.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p>• Always ensure the code source order matches to the visual reading order of Top to Bottom and Left to Right. Do not use .js to insert visual elements outside of the code source natural order.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Serious</span></p></td>
                          <td valign="top" class="td39">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-refs.html">WCAG 2.4.4<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/links">Links<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/2.4.4/2.4.4.a">WCAG 2.4.4.a (Link Purpose (In Context))</a></span></p></td>
                          <td valign="top" class="td31"><p><span>The purpose of each link MUST be able to be determined from the link text alone, or from the link text and the context. Context = same sentence, paragraph, list item, or table cell as the link, or in the table header cell for a link in a data table or ARIA techniques to associate additional text on the page with the link.</span></p>
                              <p><strong>Meaning:</strong></p>
                              <p>The purpose of each link must be able to be determined from the link text alone, or from the link text and the same sentence, paragraph, list item, or table cell as the link, or in the table header cell for a link in a data table or ARIA techniques to associate additional text on the page with the link.</p>
                              <p><strong>Implementation:</strong></p>
                              <p>Avoid "Click Here" or "Learn More" or multiple links with the same link text.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p>The purpose of each link should be able to be determined from the link text alone.</p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Serious</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-mult-loc.html">WCAG 2.4.5<span class="s3"></span></a></span><span> (AA)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/site-navigation">Site Navigation<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/aa/2.4.5/2.4.5.a">WCAG 2.4.5.a (Multiple Ways)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Multiple ways MUST be available to find other web pages on the site - at least two of: a list of related pages, table of contents, site map, site search, or list of all available web pages.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p><span>Multiple ways must be available to find other web pages on the site - at least two of:</span></p>
                              <ul>
                                  <li><span>a list of related pages,</span></li>
                                  <li><span>table of contents,</span></li>
                                  <li><span>site map,</span></li>
                                  <li><span>site search,</span></li>
                                  <li><span>or list of all available web pages.</span></li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p>&nbsp;</p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Moderate</span></p></td>
                          <td valign="top" class="td39">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-descriptive.html">WCAG 2.4.6<span class="s3"></span></a></span><span> (AA)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/headings">Headings<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/aa/2.4.6/2.4.6.a">WCAG 2.4.6.a (Descriptive Headings)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>Page headings MUST be informative.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p>Headings must be informative and clearly describe the purpose or topic that follows it.</p>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Moderate</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-descriptive.html">WCAG 2.4.6<span class="s3"></span></a></span><span> (AA)</span></p></td>
                          <td valign="top" class="td48"><ul>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/form-validation-feedback">Form Validation and Feedback</a></span><br>
                              </li>
                              <li><span class="p9"><a href="https://dequeuniversity.com/checklists/web/custom-widgets">Custom Widgets<span class="s5"></span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td41"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/aa/2.4.6/2.4.6.b">WCAG 2.4.6.b (Descriptive Labels)</a></span></p></td>
                          <td valign="top" class="td42"><p><span>Labels for form and interactive controls MUST be informative.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Labels for form and interactive controls must clearly describe the purpose of the control.</span></li>
                                  <li class="li6"><span>If multiple buttons on the page have the same name but perform different actions it must be conveyed via text associated with the individual button the distinct purpose of the individual button. <br>
                                      <i>See 3.3.2.a (Visible Labels) and 1.3.1.c (Programmatic Labels)</i></span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><span>• Avoid duplicating label text on the same page.</span></p>
                              <p><span>Use explicit form labels on form elements (select menu, inputs, checkboxes, radio buttons, buttons etc.,) and always make the text label for that control visible on form elements at all times. See 1.3.1.c (Programmatic Labels)</span></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Moderate</span></p></td>
                          <td valign="top" class="td39">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-focus-visible.html">WCAG 2.4.7<span class="s3"></span></a></span><span> (AA)</span></p></td>
                          <td valign="top" class="td47"><span class="s2"><a href="https://dequeuniversity.com/checklists/web/links">Links<span class="s5"></span></a></span></td>
                          <td valign="top" class="td30"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/aa/2.4.7/2.4.7.a"><span>WCAG 2.4.7.a (Focus Visible)</span></a></p></td>
                          <td valign="top" class="td31"><p><span>It MUST be visually apparent which page element has the current keyboard focus (i.e., as you tab through the page, you can see where you are).</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p>At the minimum, the browser's default visible focus indicator must not be disabled.</p>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><span>Consider enhancing the browsers default visible focus indicator.</span></p>
                              <p><span>The visual experience for keyboard only users should be identical to the visual experience for mouse users.</span></p>
                              <p><span>The visual focus indicator should have at least a 4.5 to 1 color contrast ratio. While the minimum requirement for WCAG is any visual focus must be present including the simple default browser 1 px dotted outline, this may be very difficult to see.</span></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/meaning-doc-lang-id.html">WCAG 3.1.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/language">Language<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/3.1.1/3.1.1.a"><span>WCAG 3.1.1.a (Default Page Language)</span></a></p></td>
                          <td valign="top" class="td42"><p><span>The language of the page MUST be identified using the HTML lang attribute.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>The language of the page must be identified using the HTML lang attribute.</span></li>
                                  <li class="li6"><span>The value of the lang attribute must be valid.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Critical</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/meaning-other-lang-id.html">WCAG 3.1.2<span class="s3"></span></a></span><span> (AA)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/language">Language<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/aa/3.1.2/3.1.2.a">WCAG 3.1.2.a (Language of Parts)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>The language of sections of content that are a different from the page’s default language MUST be identified, using the HTML lang attribute.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>The language of sections of content that are different from the page’s default language MUST be identified, using the HTML lang attribute.</span></li>
                                  <li class="li6"><span>The value of the lang attribute must be valid.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Serious</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/consistent-behavior-receive-focus.html">WCAG 3.2.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/dynamic">Dynamic Content (JavaScript, AJAX)<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/3.2.1/3.2.1.a"><span>WCAG 3.2.1.a (Context Changes (on Focus))</span></a></p></td>
                          <td valign="top" class="td42"><p><span>When a page element receives focus, it MUST NOT result in a substantial change to the page, the spawning of a pop-up window, an additional change of keyboard focus, or any other change that could confuse or disorient the user.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>The loading of a webpage must not cause another window or popup to automatically gain focus.</span></li>
                                  <li class="li6"><span>If an element receives visual focus, the keyboard focus must also be focused and not moved or redirected.</span></li>
                                  <li class="li6"><span>Elements on a page that receive focus using a keyboard must not cause an unannounced change on the page.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Critical</span></p></td>
                          <td valign="top" class="td39">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/consistent-behavior-unpredictable-change.html">WCAG 3.2.2<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/dynamic">Dynamic Content (JavaScript, AJAX)<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/3.2.2/3.2.2.a"><span>WCAG 3.2.2.a (Context Changes (on Input))</span></a></p></td>
                          <td valign="top" class="td31"><p><span>When a user inputs information or interacts with a control, it MUST NOT result in a substantial change to the page, the spawning of a pop-up window, an additional change of keyboard focus, or any other change that could confuse or disorient the user unless the user is informed of the change ahead of time.</span></p>
                              <p><strong>Meaning:</strong></p>
                              <p>When the user selects or inputs a value, a substantial change must not occur without warning the user first before the action is initiated.</p>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>A submit button should be provided on forms, even if the form can be implicitly submitted.</span></li>
                                  <li class="li6"><span>Links that open in a new window should indicate this in the link text.</span> </li>
                              </ul>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/consistent-behavior-consistent-locations.html">WCAG 3.2.3<span class="s3"></span></a></span><span> (AA)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/site-navigation">Site Navigation<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/aa/3.2.3/3.2.3.a"><span>WCAG 3.2.3.a (Consistent Navigation Patterns)</span></a></p></td>
                          <td valign="top" class="td42"><p><span>Navigation patterns that are repeated on web pages MUST be presented in the same relative order each time they appear and MUST NOT change order when navigating through the site.</span></p>
                              <p><strong>Meaning:</strong></p>
                              <p>Navigational elements that appear across pages must be presented in the same relative order across all pages of the website.</p>
                              <p><strong>Implementation:</strong></p>
                              <p>Implement a template and code library to be reused across the website to avoid changing components.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Moderate</span></p></td>
                          <td valign="top" class="td39">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/consistent-behavior-consistent-functionality.html">WCAG 3.2.4<span class="s3"></span></a></span><span> (AA)</span></p></td>
                          <td valign="top" class="td47"><ul>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/site-navigation">Site Navigation</a></span><br>
                              </li>
                              <li><span class="p9"><a href="https://dequeuniversity.com/checklists/web/custom-widgets">Custom Widgets</a></span><br>
                              </li>
                              <li><span class="p9"><a href="https://dequeuniversity.com/checklists/web/links">Links</a></span><br>
                              </li>
                              <li><span class="p9"><a href="https://dequeuniversity.com/checklists/web/form-validation-feedback">Forms: User</a></span></li>
                              <li><span class="p9"><a href="https://dequeuniversity.com/checklists/web/form-validation-feedback">Input and Validation<span class="s5"></span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td30"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/aa/3.2.4/3.2.4.a"><span>WCAG 3.2.4.a (Consistent Identification)</span></a></p></td>
                          <td valign="top" class="td31"><p><span>Elements such as labels, names, and text alternatives for content that have the same functionality across multiple web pages MUST be consistently identified.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p>Interface elements (such as links, buttons, active icons, informational icons, objects, error handling, etc.) that are repeated across webpages share and the same function are identified using a consistent implementation.</p>
                              <p><strong>Implementation:</strong></p>
                              <p>Implement a template and code library to be reused across the website to avoid changing components.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Moderate</span></p></td>
                          <td valign="top" class="td28">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-identified.html">WCAG 3.3.1<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/form-validation-feedback">Form Validation and Feedback<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/3.3.1/3.3.1.b"><span>WCAG 3.3.1.b (Errors Identification)</span></a></p></td>
                          <td valign="top" class="td42"><p><span>Efficient, intuitive and clearly identified text based alerts MUST be provided to users for form validation cues and errors.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Error message must identify which field has the error.</span></li>
                                  <li class="li6"><span>The error icon next to a field that has failed validation must identify the field; or the error must be described in text.</span></li>
                                  <li class="li6"><span>The message that indicates that form submission failed must be exposed to assistive technologies.</span></li>
                                  <li class="li6"><span>Input validation failures must be described in text. <br>
                                      <i>See 3.3.3.a (Error Suggestion)</i></span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p>Markup each field that has a data entry error with aria-invalid="true".</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>Error messages should be programmatically associated with the corresponding form field.</span></li>
                                  <li class="li6"><span>Error message should describe precisely why the element failed validation.</span></li>
                                  <li class="li6"><span>Position error message near the corresponding field so it is easy to visually associate it with the related field, especially when zooming or magnifying the screen.</span> </li>
                              </ul>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Critical</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-cues.html">WCAG 3.3.2<span class="s3"></span></a> (A)</p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/form-validation-feedback">Form Validation and Feedback<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/3.3.2/3.3.2.a"><span>WCAG 3.3.2.a (Visible Labels)</span></a></p></td>
                          <td valign="top" class="td31"><p><span>Sufficient labels for form field elements MUST be provided for all users (sighted and non-sighted).</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>The visible label must be persistent. For example, a placeholder can not be used as the only visual label for a text field. The placeholder is not visible after data is entered in the text field.</span></li>
                                  <li class="li6"><span>The visible label must convey the purpose of the form control clearly. Visible label or visible label icon (ie. hourglass for search) must be marked up as an HTML LABEL element or aria-labelledby must be used to associate the visible label with the form control. <i>See 1.3.1.c (Programmatic Labels)</i></span></li>
                                  <li class="li6"><span>The visible label must be properly positioned - directly next to or above the form field.</span></li>
                                  <li class="li6"><span>A visible group label must be present and the purpose of the group must be clear. See 1.3.1.d (Group Related Form Elements)</span></li>
                                  <li class="li6"><span>Title attribute or visibly hidden labels do not suffice as a visible label.</span> </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p>Use explicit form labels on form elements (select menu, inputs, checkboxes, radio buttons, buttons etc.,) and always make the text label for that control visible on form elements at all times. <i>See 1.3.1.c (Programmatic Labels)</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-cues.html">WCAG 3.3.2<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/form-validation-feedback">Form Validation and Feedback<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/3.3.2/3.3.2.b"><span>WCAG 3.3.2.b (Missing Instructions)</span></a></p></td>
                          <td valign="top" class="td42"><p><span>Sufficient instructions for form field elements MUST be provided.</span></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Essential instructions, needed for successful form element validation must be available in text for all users.</span></li>
                                  <li class="li6"><span>Instructions must be complete, accurate and not misleading.</span></li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <span>Place instructions in a logical location directly before or adjacent to the form field.</span>
                              <p></p>
                              <p><strong>For best customer experience, ensure that:</strong> </p>
                              <p><span>Labels or instructions should specify when an input field requires a specific format.</span></p>
                              <p><span>When an input is limited to a range of values, the label or instructions should convey this.</span></p>
                              <p><span>When additional instructions/descriptions are provided for a control, they should be programmatically associated with the control.</span></p>
                              <p><span>Instructions for controls should be clear and sufficiently descriptive.</span></p>
                              <p><span>Position instructions/descriptions near their corresponding element(s) so it is easy to visually associate them with the related element, especially when zooming or magnifying the screen.</span></p></td>
                          <td valign="top" class="td46"><p><span>Critical</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-cues.html">WCAG 3.3.2<span class="s3"></span></a></span><span> (A)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/form-validation-feedback">Form Validation and Feedback<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><span><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/3.3.2/3.3.2.c">WCAG 3.3.2.c (Required Form Fields)</a></span></p></td>
                          <td valign="top" class="td31"><p><span>Labels, instructions, or error messages must be provided when form fields require user input.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p><span>The label or legend for each form field indicates it is a required field OR text instructions at the beginning of the form or set of fields describes which fields are required (or optional) AND an error message is provided that indicates the required field(s) was not completed. <i>See 3.3.3.a (Error Suggestion)</i></span></p>
                              <p><span>• Optional fields must not be marked up with any visual or offscreen element that defines it as “Required” unless it truly is required to complete form validation.</span></p>
                              <p><strong>Implementation:</strong></p>
                              <p><span class="td33">Markup each required field with aria-required="true".</span></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>Labels or instructions should specify when an input field requires a specific format.</span></li>
                                  <li class="li6"><span>When an input is limited to a range of values, the label or instructions should convey this.</span></li>
                                  <li class="li6"><span>When additional instructions/descriptions are provided for a control, they should be programmatically associated with the control.</span></li>
                                  <li class="li6"><span>Instructions for controls should be clear and sufficiently descriptive.</span></li>
                                  <li class="li6"><span>Position instructions/descriptions near their corresponding element(s) so it is easy to visually associate them with the related element, especially when zooming or magnifying the screen.</span> </li>
                              </ul>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-suggestions.html">WCAG 3.3.3<span class="s3"></span></a></span> <span>(AA)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/form-validation-feedback">Form Validation and Feedback<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/aa/3.3.3/3.3.3.a"><span>WCAG 3.3.3.a (Error Suggestion)</span></a></p></td>
                          <td valign="top" class="td42"><p><span>If input errors are automatically detected, suggestions MUST be provided in text for fixing the input in a timely and accessible manner before the data is submitted to the server.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p><span>Error messages must:</span></p>
                              <ul>
                                  <li><span> indicate expected data format.</span></li>
                                  <li><span> indicate expected range of data values.</span></li>
                                  <li><span> instruct users how to fix the error.</span></li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p>Define a way for creating error messages, and use the same format throughout the website to make this more familiar to all users.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>Error messages should be programmatically associated with the corresponding form field.</span></li>
                                  <li class="li6"><span>Error messages should describe precisely why the element failed validation.</span></li>
                                  <li class="li6"><span>Position error message near the corresponding field so it is easy to visually associate it with the related field, especially when zooming or magnifying the screen.</span> </li>
                              </ul>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Serious</span></p></td>
                          <td valign="top" class="td39">Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-reversible.html">WCAG 3.3.4<span class="s3"></span></a></span> <span>(AA)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/form-validation-feedback">Form Validation and Feedback<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/aa/3.3.4/3.3.4.a"><span>WCAG 3.3.4.a (Error Prevention (Legal, Financial, Data))</span></a></p></td>
                          <td valign="top" class="td31"><p><span>If the user can change or delete legal, financial, student exam responses, or unrecoverable/unintentionally modified or deleted data, the changes/deletions MUST be reversible, verified, or confirmed.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>"Delete"/"Cancel" button must not immediately trigger the deletion of legal, financial, or data transaction in a database.</span></li>
                                  <li class="li6"><span>Users must have the ability to undo an accidental deletion of the aforementioned data types.</span></li>
                                  <li class="li6"><span>Users must be given the opportunity to review and edit information before data is submitted.</span></li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p><i>Deque has no further recommendation beyond WCAG Normative Standard.</i></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/ensure-compat-parses.html">WCAG 4.1.1<span class="s3"></span></a></span> <span>(A)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/markup-validity">Markup Validity<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/4.1.1/4.1.1.a"><span>WCAG 4.1.1.a (Formatting Errors)</span></a></p></td>
                          <td valign="top" class="td42"><p><span>Elements MUST have complete start and end tags.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p>Elements must not be missing closing tags.</p>
                              <p><strong>Implementation:</strong></p>
                              <p>Use HTML according to the W3C specifications.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p>Use HTML according to the W3C specifications. Verify that the HTML passes the W3C validator. <a href="https://validator.w3.org/">https://validator.w3.org/</a></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Moderate</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/ensure-compat-parses.html">WCAG 4.1.1<span class="s3"></span></a></span> <span>(A)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/markup-validity">Markup Validity<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/4.1.1/4.1.1.b"><span>WCAG 4.1.1.b (Well-Formed)</span></a></p></td>
                          <td valign="top" class="td31"><p><span>Elements MUST be nested according to their specifications.</span></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>DIV or P element must not be nested within a LABEL element.</span></li>
                                  <li class="li6"><span>Elements must not be missing closing tags.</span>                              </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p>Use HTML according to the W3C specifications.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p>Use HTML according to the W3C specifications. Verify that the HTML passes the W3C validator. <a href="https://validator.w3.org/">https://validator.w3.org/</a></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Moderate</span></p></td>
                          <td valign="top" class="td28">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/ensure-compat-parses.html">WCAG 4.1.1<span class="s3"></span></a></span> <span>(A)</span></p></td>
                          <td valign="top" class="td48"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/markup-validity">Markup Validity<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td41"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/4.1.1/4.1.1.c"><span>WCAG 4.1.1.c (Duplicate Attributes)</span></a></p></td>
                          <td valign="top" class="td42"><p><span>Elements MUST NOT contain duplicate attributes.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p>Element must not contain duplicate attributes.</p>
                              <p><strong>Implementation:</strong></p>
                              <p>Use HTML according to the W3C specifications.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p>Use HTML according to the W3C specifications. Verify that the HTML passes the W3C validator. <a href="https://validator.w3.org/">https://validator.w3.org/</a></p>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Moderate</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/ensure-compat-parses.html">WCAG 4.1.1<span class="s3"></span></a></span> <span>(A)</span></p></td>
                          <td valign="top" class="td47"><p><span class="s2"><a href="https://dequeuniversity.com/checklists/web/markup-validity">Markup Validity<span class="s3"></span></a></span></p></td>
                          <td valign="top" class="td30"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/4.1.1/4.1.1.d"><span>WCAG 4.1.1.d (Unique IDs)</span></a></p></td>
                          <td valign="top" class="td31"><p><span>Element ID attribute values MUST be unique.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p><span>Element ID attribute values MUST be unique.</span></p>
                              <p><strong>Implementation:</strong></p>
                              <p><span class="td33">Use HTML according to the W3C specifications.</span></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p>Use HTML according to the W3C specifications. Verify that the HTML passes the W3C validator. <a href="https://validator.w3.org/">https://validator.w3.org/</a></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Moderate</span></p></td>
                          <td valign="top" class="td28">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td36"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/ensure-compat-rsv.html">WCAG 4.1.2<span class="s3"></span></a></span> <span>(A)</span></p></td>
                          <td valign="top" class="td48"><ul>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/links">Links</a></span></li>
                              <li><span class="p9"><a href="https://dequeuniversity.com/checklists/web/custom-widgets">Custom Widgets</a></span><br>
                              </li>
                              <li><span class="p9"><a href="https://dequeuniversity.com/checklists/web/custom-widgets">Custom Widgets (Javascript, ARIA)</a></span><br>
                              </li>
                              <li><span class="p9"><a href="https://dequeuniversity.com/checklists/web/form-validation-feedback">Form Validation and Feedback<span class="s5"></span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td41"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/4.1.2/4.1.2.a"><span>WCAG 4.1.2.a (Name, Role, Value)</span></a></p></td>
                          <td valign="top" class="td42"><p><span>The name, role and value of page components MUST be programmatically determinable by assistive technologies.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Generic Regions or custom controls must have appropriate text labels.</span></li>
                                  <li class="li6"><span>Generic Regions or custom controls must have appropriate roles (ie. role=“generic” or role=“navigation”)</span></li>
                                  <li class="li6"><span>The user state of an element must be correctly conveyed. (ie. Expanded / Collapsed; selected, etc...).</span></li>
                                  <li class="li6"><span>When native HTML elements are not available, such as for tabs, modals and other dynamic widgets - ARIA must be used to indicate name, role and value.</span>                              </li>
                              </ul>
                              <p><strong>Implementation:</strong></p>
                              <p>Use native HTML whenever possible and according to the W3C specifications.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <ul>
                                  <li class="li6"><span>Use buttons to allow users to activate scripted functionality (form submission, play/pause, etc).</span></li>
                                  <li class="li6"><span>Use links to allow users to activate the user-agent to change focus or to navigate to a new URL.</span></li>
                                  <li class="li6"><span>If an element looks like a link, it should act like a link (change browser focus or URL) and be a link (or have a role="link")</span> </li>
                              </ul>
                              <p></p></td>
                          <td valign="top" class="td46"><p><span>Critical</span></p></td>
                          <td valign="top" class="td39">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td25"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/ensure-compat-rsv.html">WCAG 4.1.2<span class="s3"></span></a></span> <span>(A)</span></p></td>
                          <td valign="top" class="td47"><ul>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/custom-widgets">Custom Widgets (JavaScript, ARIA)<span class="s3"></span></a></span></li>
                              <li><span class="p8"></span><span class="p9"><a href="https://dequeuniversity.com/checklists/web/form-validation-feedback">Form Validation and Feedback<span class="s5"></span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td30"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/4.1.2/4.1.2.b"><span>WCAG 4.1.2.b (Custom Controls)</span></a></p></td>
                          <td valign="top" class="td31"><p><span>HTML markup MUST meet W3C specifications and facilitate accessibility support with assistive technologies.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <ul>
                                  <li class="li6"><span>Elements using ARIA, must have all the ARIA attributes required for it’s role and must use valid ARIA attribute and values as defined by the WAI-ARIA group of the W3C.</span></li>
                                  <li class="li6"><span>An element that visually appears like a button or has an ARIA role of button must function the same as a native button. The custom button must activate with enter.</span></li>
                                  <li class="li6"><span>When native HTML elements are not available, such as for tabs, modals and other dynamic widgets - ARIA must be used to indicate name, role and value.</span> </li>
                              </ul>
                              <p>&nbsp;</p>
                              <p><strong>Implementation:</strong></p>
                              <p>Use native HTML whenever possible and according to the W3C specifications.</p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td35"><p><span>Critical</span></p></td>
                          <td valign="top" class="td28">Auto &amp; Manual</td>
                      </tr>
                      <tr>
                          <td valign="top" class="td57"><p><span class="s2"><a href="https://www.w3.org/TR/UNDERSTANDING-WCAG20/ensure-compat-rsv.html">WCAG 4.1.2<span class="s3"></span></a></span> <span>(A)</span></p></td>
                          <td valign="top" class="td37"><ul>
                              <li><span class="s2"><a href="https://dequeuniversity.com/checklists/web/custom-widgets">Custom Widgets (JavaScript, ARIA)<span class="s3"></span></a></span></li>
                              <li><span class="p8"></span><span class="p9"><a href="https://dequeuniversity.com/checklists/web/form-validation-feedback">Form Validation and Feedback<span class="s5"></span></a></span></li>
                          </ul>                              </td>
                          <td valign="top" class="td61"><p><a href="https://dequeuniversity.com/class/dequeway/interpreting/wcag/a/4.1.2/4.1.2.c"><span>WCAG 4.1.2.c (Compatibility)</span></a></p></td>
                          <td valign="top" class="td62"><p><span>Document features and components MUST be compatible with assistive technologies.</span></p>
                              <p></p>
                              <p><strong>Meaning:</strong></p>
                              <p>Features, content and components must be compatible with the use of ONLY assistive technology. If something is not available and compatible with assistive technology changes to the design, development, or UX are required.</p>
                              <p><strong>Implementation:</strong></p>
                              <p><span>Use native HTML whenever possible and according to the W3C specifications.</span></p>
                              <p><strong>For best customer experience, ensure that:</strong></p>
                              <p><i>No Best Practice Recommendations</i></p>
                              <p></p></td>
                          <td valign="top" class="td66"><p><span>Critical</span></p></td>
                          <td valign="top" class="td59">Auto &amp; Manual</td>
                      </tr>
                  </tbody>
              </table>