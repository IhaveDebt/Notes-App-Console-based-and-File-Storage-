# notes_app.rb
require "json"

class NotesApp
  FILE_NAME = "notes.json"

  def initialize
    @notes = load_notes
  end

  def run
    loop do
      puts "\n--- Notes App ---"
      puts "1. Create a Note"
      puts "2. View All Notes"
      puts "3. Search Notes"
      puts "4. Delete a Note"
      puts "5. Exit"
      print "Choose an option: "
      choice = gets.chomp.to_i

      case choice
      when 1 then create_note
      when 2 then view_notes
      when 3 then search_notes
      when 4 then delete_note
      when 5 then save_and_exit
      else
        puts "❌ Invalid option, try again."
      end
    end
  end

  private

  def create_note
    print "Enter title: "
    title = gets.chomp
    print "Enter content: "
    content = gets.chomp
    note = { "title" => title, "content" => content, "created_at" => Time.now }
    @notes << note
    puts "✅ Note created successfully!"
  end

  def view_notes
    if @notes.empty?
      puts "No notes available."
    else
      @notes.each_with_index do |note, index|
        puts "#{index + 1}. #{note['title']} (#{note['created_at']})"
      end
    end
  end

  def search_notes
    print "Enter keyword to search: "
    keyword = gets.chomp.downcase
    results = @notes.select { |n| n["title"].downcase.include?(keyword) || n["content"].downcase.include?(keyword) }

    if results.empty?
      puts "No matching notes found."
    else
      results.each do |note|
        puts "\n🔍 #{note['title']} (#{note['created_at']})"
        puts note["content"]
      end
    end
  end

  def delete_note
    view_notes
    print "Enter note number to delete: "
    index = gets.chomp.to_i - 1
    if index >= 0 && index < @notes.size
      removed = @notes.delete_at(index)
      puts "🗑 Deleted '#{removed['title']}'"
    else
      puts "❌ Invalid number."
    end
  end

  def save_and_exit
    File.write(FILE_NAME, JSON.pretty_generate(@notes))
    puts "💾 Notes saved. Goodbye!"
    exit
  end

  def load_notes
    File.exist?(FILE_NAME) ? JSON.parse(File.read(FILE_NAME)) : []
  end
end

# Start the app
NotesApp.new.run
